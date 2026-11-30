# Plan U88: Seiten im Benutzermenü

Spec: `docs/superpowers/specs/2026-11-30-u88-benutzermenue-zeile-mit-wert-design.md`. Entscheidung: `docs/skalen.md`
30.11. Ticket: keines bis zur Abnahme (Hendrik); Commits `Ticket #TBD-U88: …` (englisch), vor dem Push umgeschrieben.

## Abweichung von der Spec (Orchestrator, 30.11.)

**Flache Liste statt `entries` am Eintrag.** `state.proto` kennt bisher keine rekursive Nachricht; ob msgbuf
`repeated Entry entries` in `Entry` erzeugt, ist ungeprüft. Darum bleibt `MenuState.items` flach:

- `EntryType` bekommt `PAGE` (`@Name("page")`): eine Wahlzeile mit `id` (`"page:<n>"`), `label` (Titel) und `value`.
- `Entry` bekommt `string page` (die `id` der Seite, zu der Überschrift, Trenner oder Eintrag gehört; fehlt er: erste
  Ebene) und `string value` (nur an `PAGE`).
- Die Einträge einer Seite folgen in `items` direkt ihrer Wahlzeile. Die Seiten-ID geht nie an den Server zurück.

Alles andere wie in der Spec.

## Ausgangslage

- Engine-Basis: `CWS/CWS_30506_ui_pass_2_table_look_menu` @ `cc077d3579` (!2515, Schalter im Menü). Neuer lokaler
  Branch `local/u88_user_menu_pages` in neuem Worktree `_Working-Tree/tl8-wt-u88`; nach dem Anlegen
  `.claude/scripts/local-m2.sh` (falls kein Repo) und `.claude/scripts/rebuild-stale.sh`, JDK 21.
- Menü heute: `AbstractMenuElement.createControl` macht je Gruppe/Quelle eine `ContextMenuContribution` (mit
  Überschrift = `label()`); `ContextMenuOpener.assemble` baut daraus `List<MenuEntry>` (Trenner zwischen Beiträgen,
  Überschrift vor beschrifteten, IDs `"<beitrag>:<index>"`); `ReactMenuControl.updateItems` schreibt `MenuState.items`;
  `TLMenu.tsx` zeichnet mit `Menu`/`MenuItem`/`MenuHeader`/`MenuSeparator` aus `bridge/menu.tsx`.
- Auswahl: `ReactMenuControl.handleSelectItem` schließt (`close()`) und ruft den Handler;
  `ContextMenuOpener.handleSelect` versteckt (`_renderer.hide()`), leert `_active`, ruft `notifyClosed()`, führt aus.
- Renderer mit echtem Menü: `ViewServlet.createWindowMenuOpener` (`ViewServlet.java:~658`) und
  `ReactViewComponent` (`tl-chat-classic`, `~357`). Weitere `MenuRenderer` nur in Tests und `ViewCheck` (`tl-ai-views`).
- Paket: `menu.css`; der Eintrag mit Weg wurde in `7e52647335` entfernt (`git show 7e52647335 --
  tl-design-system/src/components/menu/menu.css` zeigt die Regeln `.tl-menu__item--nav .tl-menu__value` und
  `.tl-menu__item--nav .tl-menu__chevron`).
- DOM-Gates sind die Testdateien, die `lib/browser.mjs` importieren (`tools/run-tests.mjs`).

## Aufgaben

Reihenfolge: 1 → 2; 3 unabhängig; 4 nach 1 und 3; 5 nach 1; 6 nach 2; 7 zuletzt. Jede Aufgabe endet mit einem
Commit; Gates je Aufgabe unten.

### 1. Draht und Zusammensetzen (`com.top_logic.layout.react`, Sonnet)

1. `state.proto`, `MenuState`: `EntryType.PAGE` mit JavaDoc („A row opening a page of the menu: its label is the
   title, its value the choice in force on it.“); `Entry.page` (string, JavaDoc: die ID der Seite, absent = erste
   Ebene; `{@link #id}` des `PAGE`-Eintrags) und `Entry.value` (string, nur an `PAGE`). Felder ans Ende der Nachricht.
2. `ReactMenuControl.MenuEntry`: Felder `page` und `value` (beide nullable) ans Ende des Records; die bestehenden
   Konstruktoren delegieren mit `null`. Fabriken `MenuEntry.page(String id, String label, String value)` und
   `MenuEntry#onPage(String pageId)` (Kopie mit gesetzter Seite). `updateItems` schreibt für `PAGE` `id`, `label`,
   `value` (falls nicht leer); für jeden Eintrag mit `page != null` `MenuState.Entry.PAGE__PROP`. Konstantennamen
   aus dem generierten `MenuState` ablesen, nicht raten.
3. Neuer Record `MenuPage(String label)` in `…/control/overlay/` (SPDX-Kopf, Klassen-JavaDoc): Seiten werden über
   **Identität** gruppiert (gleiche Instanz = gleiche Seite), nicht über `equals` des Labels — darum `record` mit
   überschriebenem `equals`/`hashCode` auf Identität **oder** finale Klasse; Plan-Review entscheidet anhand der
   Konventionen im Paket.
4. `ContextMenuContribution`: optionales Feld `MenuPage page()` mit neuem Konstruktor (bestehende unverändert).
5. `ContextMenuOpener.assemble`:
   - Beiträge ohne Seite wie heute.
   - Beitrag mit Seite `p`, die noch nicht begonnen hat: Trenner, wenn vorher etwas steht **und** der unmittelbar
     vorige sichtbare Beitrag nicht selbst auf einer Seite lag (aufeinanderfolgende Wahlzeilen bilden einen
     Abschnitt); dann `MenuEntry.page("page:" + n, p.label(), null)`; danach die Einträge des Beitrags mit
     `onPage(id)`. Überschrift des Beitrags nur, wenn die Seite **mehr als einen** sichtbaren Beitrag hat (eine
     Seite mit einer Gruppe hat ihren Titel); Trenner zwischen den Beiträgen derselben Seite wie heute, mit `onPage`.
   - Beiträge einer Seite stehen in der Konfiguration hintereinander; ein späterer Beitrag mit einer schon
     abgeschlossenen Seite ist ein Programmierfehler (`IllegalStateException`).
   - Wert: nach dem Zusammensetzen je Seite das Label des ersten Eintrags mit `active && !toggle`; den
     `PAGE`-Eintrag durch einen mit diesem `value` ersetzen.
   - Eine Seite ohne sichtbaren Beitrag erzeugt nichts (folgt aus „nur sichtbare Beiträge“).
6. Schalter lässt offen:
   - `MenuRenderer` bekommt `default void update(List<MenuEntry> items) {}` (JavaDoc: zeigt neue Einträge im offenen
     Menü; ein Renderer ohne offenes Menü ignoriert es).
   - `ContextMenuOpener.handleSelect`: ist `cmd != null && cmd.isToggle()`: **nicht** verstecken, `_active` behalten,
     ausführen, dann `assemble(currentReactContext(), _active)` neu und `_renderer.update(menu.items())`;
     `_activeCommands` auf das neue Ergebnis setzen. Sonst wie heute.
   - `ReactMenuControl.handleSelectItem`: `close()` nur, wenn der gewählte Eintrag kein `toggle` ist (Eintrag über
     die ID in `_entries` finden wie `stateOf`).
   - `ViewServlet.createWindowMenuOpener` und `ReactViewComponent`: `update` → `menu.updateItems(items)`.
7. Tests (`com.top_logic.layout.view/src/test/java/test/com/top_logic/layout/view/command/TestContextMenuOpener.java`,
   dort liegt der `RecordingRenderer`): Seite mit einem Beitrag (Zeile, Einträge mit `page`, keine Überschrift,
   Wert = aktive Alternative); Seite mit zwei Beiträgen (Überschriften, Trenner, Wert aus dem ersten mit Alternative,
   ein Schalter-Beitrag liefert keinen Wert); zwei Seiten hintereinander ohne Trenner zwischen den Zeilen; leere
   Seite erzeugt nichts; Schalter: kein `hide`, ein `update` mit umgelegtem `active`, `_active` bleibt (zweite
   Auswahl wirkt). `TestControlStateSchema`: neue Felder. `RecordingRenderer` zeichnet `update` auf.
   `ReactMenuControl`: Test, dass ein Schalter `open` nicht auf `false` setzt (bestehender
   `TestReactMenuControl`).

**Gates:** `mvn -B install -pl com.top_logic.layout.react,com.top_logic.layout.view` und
`mvn -B test -DskipTests=false -pl com.top_logic.layout.react,com.top_logic.layout.view -Dtest=<FQN>` für die
genannten Tests; `tl-chat-classic`, `tl-ai-views` kompilieren (`mvn -B install -pl tl-chat-classic,tl-ai-views`).

### 2. Konfiguration `<page>` (`com.top_logic.layout.view`, Sonnet)

1. Neue Klasse `PageCommandSource implements ViewCommandSource` in `…/view/command/` (SPDX, JavaDoc):
   `Config` mit `@TagName("page")`, `@ClassDefault`, `label` (geerbt, optional), Liste `getSources()`
   (`PolymorphicConfiguration<? extends ViewCommandSource>`) mit `@DefaultContainer`, damit
   `<page><label>…</label><density-commands/><table-view-commands/></page>` ohne Zwischenelement geht. Plan-Review
   prüft die Schreibweise gegen ein bestehendes Beispiel mit `@DefaultContainer` und polymorpher Liste (und gegen
   die TypedConfiguration-Fallen in der Engine-`CLAUDE.md`).
   `getCommands(context)`: alle Befehle der Quellen hintereinander (für Verwender außerhalb eines Menüs);
   `getSources()` für das Menü; `title()` = eigenes Label, sonst das der einzigen Quelle.
2. `AbstractMenuElement.createControl`: Quelle `PageCommandSource` → eine `MenuPage(heading(title))` und je innerer
   Quelle eine `ContextMenuContribution(setter, commands, heading(label), page)`. Andere Quellen wie heute.
3. `user-menu.view.xml`: `<command-sources>` wie in der Spec (Label `Appearance`/`Darstellung`); Kommentar über
   den Quellen nachziehen (Wahlzeilen, Seiten). Mit `XMLPrettyPrinter` normalisieren
   (`mvn exec:java@normalize-layouts` oder der Weg aus `build-conformance.md`).
4. Overlay der Demo (`com.top_logic.demo.react/…/user-menu.view.xml`) prüfen: trägt es eigene Quellen, bleiben die
   in der ersten Ebene.
5. JavaDoc → `tools/check-messages-en.sh` (Projekt-Repo) erzeugt `messages_en`; `messages_de` nachziehen.
6. Test in `layout.view`: ein Menü mit `<page>` aus XML geladen ergibt zwei Beiträge mit derselben `MenuPage`;
   Titel ohne eigenes Label = Label der Quelle. Vorbild: `TestMenuTriggerVisibility` (lädt Menüs aus XML).

**Gates:** wie 1, dazu `tools/check-messages-en.sh` grün.

### 3. Paket (`tl-design-system`, Sonnet)

1. `menu.css`, nach `.tl-menu__item--check`:
   - Wahlzeile: `.tl-menu__item--nav .tl-menu__value` und `.tl-menu__item--nav .tl-menu__chevron` aus `7e52647335^`
     zurück (Kommentar: U88 statt Z9/#30102).
   - Rückweg: `.tl-menu__item--back .tl-menu__chevron` (vor dem Titel, `icon-secondary`, nicht schrumpfend); der
     Titel trägt `tl-type-body-strong` über die Klasse am Element, nicht im CSS.
   - Seite: `.tl-menu__page` (`display: flex; flex-direction: column;`), Einblenden per `@keyframes` mit
     `var(--tl-duration-…)`/`var(--tl-easing-…)` (Namen aus `tokens.json` ablesen, nur bestehende Tokens),
     Richtung über `data-tl-state~="back"` am `.tl-menu__page` (Zustand = Attribut). Keine eigene
     `prefers-reduced-motion`-Regel: die globale in `base.css` gilt.
2. `menu.contract.md`: Typ `page`, Felder `page`/`value`, Klassen `--nav`, `--back`, `__value`, `__chevron`,
   `__page`, Attribut `data-tl-state="back"`, Tastaturtabelle aus der Spec, „ein Schalter lässt das Menü offen“.
3. `menu.spec.html`: Benutzermenü erste Ebene (drei Wahlzeilen, eine mit langem Label → Ellipse) und Seite
   „Darstellung“ (Rückweg, Dichte, Tabellen mit zwei Schaltern).
4. Tests: was `lint-css`, Vertrags- und Klassen-Tests für neue Klassen verlangen (`tools/lint-css.mjs`
   Modifier-Liste, `test/contracts-*.test.mjs`); neues DOM-Gate `test/menu-dom.test.mjs` (importiert
   `lib/browser.mjs`, Vorbild `tabellenmenues-dom.test.mjs`): im Specimen steht `__value` und `__chevron` einer
   Wahlzeile auf einer Linie mit dem Label, das lange Label ist abgeschnitten (`scrollWidth > clientWidth`), Wert und
   Chevron behalten ihre Breite.

**Gates:** `npm run build`, `npm test`, `npm run test:dom`, `node tools/lint-css.mjs` grün.

### 4. Client (`com.top_logic.layout.react/react-src`, Sonnet)

1. `TLMenu.tsx`:
   - `page: string | null` im Zustand; beim Schließen (`open` → false) auf `null`.
   - Erste Ebene: Einträge ohne `page`; ein `PAGE`-Eintrag als `MenuItem` mit `className="tl-menu__item--nav"`,
     `trailing` = `<span className="tl-menu__value tl-type-body">{value}</span>` (wenn vorhanden) und Chevron
     (`ThemeIcon` bzw. das Icon, das `7e52647335^` in `TableViewOptions.tsx` für `__chevron` nutzte); `onSelect`
     öffnet die Seite (kein Server-Kommando).
   - Seite: `<div className="tl-menu__page" data-tl-state=…>` mit Rückweg-`MenuItem`
     (`className="tl-menu__item--back"`, Label = Titel, Chevron vorn), `MenuSeparator`, dann die Einträge mit
     `page === id` wie heute gezeichnet.
   - Tasten (am `Menu`, vor dem Roving): `ArrowRight` auf einer Wahlzeile öffnet; `ArrowLeft` auf der Seite und
     `Escape` auf der Seite gehen zurück (Escape mit `preventDefault` **und** `stopPropagation`, damit
     `usePopupSurface` nicht schließt — Plan-Review prüft, wo Escape heute abgefangen wird).
   - Fokus: nach dem Öffnen der erste wählbare Eintrag der Seite (nicht der Rückweg); nach dem Zurück die Wahlzeile
     der Seite (per `id` des `PAGE`-Eintrags als DOM-`id`, eindeutig gemacht mit `controlId`).
   - Breite: beim ersten Zeichnen offen die Breite der Oberfläche messen und als `minWidth` setzen, bis das Menü
     schließt. `Menu` bekommt dafür eine optionale Prop `style`, die mit dem Stil der Oberfläche zusammengeführt
     wird; kein Wert im CSS.
2. `bridge/menu.tsx`: nur, was 1 braucht (`style`-Prop); Roving bleibt, weil nur die gezeigte Ebene im DOM steht.
3. Vitest (`bridge/menu.test.tsx` bzw. ein Test zu `TLMenu`): Wahlzeile zeigt Wert, öffnet per Klick und →,
   Rückweg per Klick, ←, Escape; Escape auf erster Ebene schließt (sendet `close`); Fokusziele; Wiederöffnen
   beginnt auf erster Ebene; ein `update` der `items` bei offener Seite bleibt auf der Seite.

**Gates:** `mvn -B install -pl com.top_logic.layout.react` (Vitest und Typecheck laufen im Build) grün.

### 5. MUI-Adapter (`com.top_logic.layout.react.mui`, Sonnet)

`MuiMenuAdapter.tsx` folgt dem Vertrag: Seiten mit Rückweg und Wert, dieselben Tasten; der Kommentar „The contract
has no submenus“ wird ersetzt. Vitest wie in 4.3 für den Adapter. **Gates:**
`mvn -B install -pl com.top_logic.layout.react.mui` grün.

### 6. Doku (`tl-docs`, Sonnet)

Artikel, der das Benutzermenü und `<command-sources>` beschreibt (`view-layer/app-shell.md`, sonst `overlays.md`):
`<page>` mit Beispiel aus der Spec, Wert, Titel, „ein Overlay kann eine Quelle als Seite beitragen“. **Gate:**
`TestDocumentation` im Build von `layout.view` mit Tests.

### 7. Abnahme (Orchestrator)

1. Alle Gates: `npm test`, `npm run test:dom`, `lint-css`; Maven `layout.react`, `layout.view`,
   `layout.react.mui`, `tl-chat-classic`, `tl-ai-views` mit `-DskipTests=false`; `check-messages-en.sh`.
2. Lokale Demo (`tl-demo-react`, Memory „Lokale Demo statt Docker“, Kopf von `components.css` prüfen): Fenster
   1469 × 812, hell und dunkel, normal und kompakt; jede Zeile der Tabelle „Verhalten“ der Spec mit Maus und
   Tastatur; Schalter ohne Reload in zwei Tabellen und nach Reload; Menü ganz sichtbar ohne Scrollen.
3. Hendrik zeigen. Erst nach „passt“: Ticket anlegen und annehmen, Commits umschreiben, Branch
   `CWS/CWS_<ticket>_user_menu_pages`, Push nur nach Freigabe.

## Bekannte Fallen

- `messages_en.properties` nie von Hand; JavaDoc der neuen Klassen und Config-Properties erzeugt Schlüssel.
- Neue `.java`: SPDX-Kopf und Klassen-JavaDoc; neue/geänderte XML normalisiert (`build-conformance.md`).
- `{@link}` statt `{@code}` für Symbole; in `.proto` `{@link #feld}`.
- Lokal immer `mvn clean install` (Memory „Lokale Builds immer clean“), JDK 21.
- Alte Paketkopie im `target` der Demo (Memory „Alte Paket-Kopie im target“).

## Korrekturen nach dem Plan-Review (30.11., Opus) — gelten vor dem Text der Aufgaben

**Aufgabe 1**
- 1.1: Die erzeugten Dateien gehören in den Commit: `MenuState.java`, `impl/MenuState_Impl.java`,
  `react-src/state/control-state.ts` (Vorbild `afabcdb0cb`). Konstanten: `MenuState.Entry.PAGE__PROP`, `VALUE__PROP`.
- 1.3: `MenuPage` ist eine `final class` mit Feld `_label`, ohne `equals`/`hashCode` (Identität), kein Record.
- 1.5: Seite in Seite gibt es nicht (Konfiguration: `<page>` in `<page>` → Konfigurationsfehler in Aufgabe 2).
  Zwischen den Gruppen einer Seite: Trenner und Überschrift wie heute.
- 1.6: `ReactMenuControl.handleSelectItem` lehnt eine ID ab, die zu keinem `ITEM` gehört (auch `"page:n"`), mit
  derselben Ausnahme wie ein nicht ausführbarer Eintrag, **bevor** es schließt. Liefert das erneute `assemble` nach
  einem Schalter `null`, schließt der Opener wie bei einer Alternative (kein NPE).
- 1.7: Tests je Modul getrennt laufen lassen (oder `-Dsurefire.failIfNoSpecifiedTests=false`). Zusätzlich: eine
  `selectItem`-Anfrage mit Seiten-ID wird abgelehnt, das Menü bleibt offen.

**Aufgabe 2**
- 2.1 Annotationen (Vorbild `GenericViewCommand.java:56-74`, `CommandGroup` in `AbstractMenuElement.java:166-172`):
  `@InApp` an der Klasse; `Config` mit `@TagName("page")`, `@ClassDefault(PageCommandSource.class)`; Getter
  `@Name("sources") @DefaultContainer @EntryTag("command-source") @Options(fun = AllInAppImplementations.class)
  @TreeProperty List<PolymorphicConfiguration<? extends ViewCommandSource>> getSources()`.
- 2.1 Titel: eigenes Label, sonst das der **einzigen** Quelle; mehrere Quellen ohne Label → Konfigurationsfehler
  beim Instanziieren (ebenso eine `PageCommandSource` unter den Quellen einer Seite).
- 2.6 Test über `region.executeCommand(MenuRegionControl.CMD_OPEN_MENU, Map.of())` mit aufzeichnendem Renderer;
  Setup mit `ModuleTestSetup.setupModule(...)` wie `TestTableViewCommands.java:86-90`.

**Aufgabe 3**
- `test/tabellenmenues.test.mjs:247-252` („Menü: kein Eintrag mit Weg mehr“) samt Kommentar durch den positiven
  Test ersetzen (Regel, Vertrag und Specimen kennen `--nav`, `__value`, `__chevron`, `--back`).
- Keine eigenen `@keyframes`: das Menü liest die bestehenden `tl-slide-in-forward`/`tl-slide-in-backward`
  (`slide.css:6-24`); Zustandswort `backward` wie `tile-stack.css:32-37`, `wizard.css:55-63`; `tl-menu` in
  `slide.contract.md` als Leser eintragen. Nur die ankommende Ebene wird animiert (keine Kopie der gehenden im DOM).
- Trenner auf der Seite: Selektor `menu.css:95-98` um `.tl-menu__page > .tl-divider` und
  `.tl-menu__page > .tl-menu__separator` ergänzen.
- `tools/lint-css.mjs:202-203`: `'tl-menu__item': new Set(['danger', 'check', 'nav', 'back'])`.
- Vertrag nennt jedes gelesene Token (`contracts.test.mjs:29-42`): `--tl-icon-secondary`, `--tl-text-secondary`,
  die Dauer und das Easing aus `slide.css`.
- Zwischen Label- und Wert-`span` ein Leerzeichen im Markup (zugänglicher Name „Theme System“, nicht „ThemeSystem“).
- DOM-Gate Ellipse: das Specimen setzt eine schmale Hülle über **seinen eigenen `<style>`-Block** (kein Inline-Style,
  `test/lib/component.mjs:35-36`); das Benutzermenü selbst bekommt keine Maximalbreite. Das Gate prüft außerdem, dass
  beim Seitenwechsel keine waagrechte Scrollleiste entsteht.

**Aufgabe 4**
- `bridge/menu.tsx`: `Menu` bekommt `style` (zusammengeführt mit dem Stil der Oberfläche), `onKeyDown` (läuft vor dem
  Roving; behandelt es die Taste, `preventDefault`) und `layoutKey` (an `usePopupSurface`, `popup-surface.ts:9-10,
  76-80`; die Seiten-ID, damit die Platzierung nach dem Wechsel neu rechnet). `MenuItem` bekommt `leading`
  (Element vor dem Label, für den Rückweg) und `labelClassName` (für `tl-type-body-strong` am Titel; kein
  `font-weight` im CSS).
- Chevrons: Wahlzeile `trailing` = Wert-`span` + `ThemeIcon` mit `ICON_NEXT` und `className="tl-menu__chevron tl-icon-sm"`;
  Rückweg `leading` = `ICON_PREVIOUS` mit derselben Klasse (`icons.ts:132,135`). Altes Markup als Vorlage:
  `git show 1da95015cd^:com.top_logic.layout.react/react-src/controls/table/TableViewOptions.tsx` Zeilen 428-433.
- Escape: `preventDefault` reicht (`keyboard-dispatcher.ts:205-209, 278`, Vorbild `useEscapeClose`), kein
  `stopPropagation` nötig.
- Animation über `useKeyedTransition({…, state: true})` (`transition.ts:279`, Vorbild `TLWizard.tsx:92-97`).
- Breite: bei jedem Ebenenwechsel `minWidth = max(bisher, gemessen)`; beim Schließen zurücksetzen. Zugänglicher
  Name des Rückwegs = Titel (der Chevron ist `aria-hidden`).
- Gate: Vitest läuft nur mit `-DskipTests=false` (`com.top_logic.layout.react/pom.xml:121-139`):
  `mvn -B clean install -DskipTests=false -pl com.top_logic.layout.react` oder Vitest direkt.

**Aufgabe 5**: Seiten-Handler vor `useEscapeClose` (`MuiMenuAdapter.tsx:166, 202`), `firstItemId` (`:190`) je Ebene.
Gate mit `-DskipTests=false`.

**Aufgabe 6**: zusätzlich `view-layer/tables.md:118` („lists it after `<density-commands/>`“) auf die Seite
„Darstellung“ umschreiben.

**Nicht Teil davon**: Spiegelung für Schreibrichtung rechts-nach-links (wird im Paket bisher nirgends behandelt).

## Nachtrag nach der Sichtprüfung (30.11., Hendrik) — Aufgaben 8–10

Stand: `local/u88_user_menu_pages` @ HEAD in `tl8-wt-u88` (Aufgaben 1–6 fertig). Entscheidung `skalen.md` 30.11.
„Nachgezogen“, Spec-Tabelle „Verhalten“ (Zeilen mit „Nachtrag 30.11.“).

### 8. Eine Wahl auf einer Seite lässt das Menü offen (Server, Client)

- Regel: ein `ITEM` mit `page != null` **oder** `toggle` lässt das Menü offen; jeder andere Eintrag schließt wie heute.
  Damit gilt für Alternativen auf einer Seite derselbe Weg wie für Schalter.
- `ReactMenuControl.handleSelectItem`: `close()` nur, wenn weder `entry.toggle()` noch `entry.page() != null`.
- `ContextMenuOpener.handleSelect`: dieselbe Regel statt nur `cmd.isToggle()`; dafür beim Zusammensetzen je ID merken,
  ob der Eintrag auf einer Seite steht (z. B. `Set<String>` der IDs mit Seite in `Assembly`), nicht aus dem Befehl
  raten. Nach dem Ausführen neu zusammensetzen und `update` wie beim Schalter (Wert der Wahlzeile zieht nach).
- Befehle, deren Wirkung die Seite neu lädt (Sprache): das Menü verschwindet mit dem Neuladen; nichts Besonderes tun,
  aber im Test prüfen, dass `update` nach einem Befehl ohne offenes Menü (Renderer schon geschlossen) nichts wirft.
- Client: nach `update` bleibt die Seite stehen (schon so) und der Fokus auf dem gewählten Eintrag (per ID
  wiederfinden, falls React das Element ersetzt).
- Tests: `TestContextMenuOpener` (Alternative auf Seite: kein `hide`, `update` mit neuem `active` und neuem Wert
  der Wahlzeile; Befehl der ersten Ebene: `hide` wie bisher), `TestReactMenuControl` (Alternative auf Seite: `open`
  bleibt `true`), Vitest (Fokus bleibt auf dem gewählten Eintrag nach `update`). Vertrag `menu.contract.md` und
  `tl-docs` (`app-shell.md`) nachziehen: „eine Wahl auf einer Seite lässt das Menü offen“.

### 9. Ein zweiter Klick auf den Auslöser schließt (Client)

- Befund 30.11.: offenes Benutzermenü, Klick auf den Avatar → Menü bleibt offen (`aria-expanded="true"`): das
  `pointerdown` außerhalb schließt (`useCloseOnOutsidePress`), der folgende Klick des Auslösers öffnet über
  `MenuRegionControl.CMD_OPEN_MENU` neu.
- Lösung über den bestehenden Mechanismus, kein neuer: der Client des Auslösers (das Element, das `openMenu` sendet —
  finden über `CMD_OPEN_MENU`/`"openMenu"` in `react-src`) fragt `pressClosedSurface()` (`bridge/outside-press.ts`)
  und sendet nichts, wenn die Geste das Menü schon geschlossen hat; oder er nutzt `usePopupTrigger`
  (`bridge/popup-trigger.ts`), wenn das ohne Umbau passt. Plan-Review entscheidet anhand des Codes, welcher der beiden
  Wege der vorgesehene ist.
- Gilt für jeden Menü-Auslöser mit `data-tl-trigger="click"` (Benutzermenü, Entwicklung, …), nicht nur den Avatar.
- Test: Vitest (offen → Klick auf Auslöser → `close` gesendet bzw. kein `openMenu`, Menü zu).

### 10. Fokus auf die Alternative in Kraft; Platz des Icons vor der Wahlzeile (Client, Paket)

- Fokus beim Öffnen einer Seite: der Eintrag der Seite mit `active && !toggle`, sonst der erste wählbare.
- Platz des Icons: trägt ein Eintrag der ersten Ebene ein Icon, rendert jede Wahlzeile vorn einen leeren
  Icon-Platz (`<span class="tl-menu__icon tl-icon-sm" aria-hidden="true"></span>`) — Breite aus `tl-icon-sm`,
  kein Wert im CSS. Plan-Review prüft, ob `tl-icon-sm` an einem leeren `span` die Breite setzt (sonst kleine Regel im
  Paket, z. B. `.tl-menu__item--nav .tl-menu__icon:empty`, gegen `lint-css`). Specimen zeigt die erste Ebene mit
  Icons und Wahlzeilen fluchtend; DOM-Gate `menu-dom.test.mjs`: Label der Wahlzeile beginnt bündig mit dem Label
  eines Eintrags mit Icon (± 0,5 px).
- MUI-Adapter: Fokusregel und Platz (über `ListItemIcon` leer) gleich.

**Gates wie Aufgaben 1–6**, dazu Abnahme in der lokalen Demo: Theme „Hell“ wählen → Menü bleibt offen, Seite
„Theme“ zeigt „Hell“ in Kraft, zurück → Zeile zeigt „Hell“; Klick auf Avatar schließt; Klick daneben schließt;
Escape wie gehabt; „Abmelden“/„Einstellungen“ schließen.

### Korrekturen nach dem Plan-Review des Nachtrags (30.11., Opus) — gelten vor 8–10

- **Aufgabe 9 entfällt.** `TLMenuRegion.handleClick` fragt schon `pressClosedSurface()` (`TLMenuRegion.tsx:55-63`);
  mit echtem Zeiger schließt ein zweiter Klick auf den Avatar das Menü (Orchestrator nachgeprüft 30.11.). Der Befund
  kam von zwei Klicks, bevor das Menü offen war. Optional ein Vitest für `TLMenuRegion` als Wache.
- **8:** kein eigenes `Set<String>`; eine Regel `MenuEntry#keepsMenuOpen()` (`toggle() || page() != null`), genutzt
  in `ReactMenuControl.handleSelectItem` und in `ContextMenuOpener.handleSelect` (Eintrag per ID in den `items` der
  `Assembly` nachschlagen). Kein Code zum „Fokus wiederfinden“ (Einträge haben `key=item.id`). Test statt „`update`
  ohne offenes Menü“: ein Befehl, der beim Ausführen den Close-Handler auslöst → `assemble` auf leerem `_active`
  liefert `null` → `close()`, kein `update`. Vitest: fokussieren und Enter, nicht `click()`.
- **8, Regel festhalten:** eine `<page>` trägt nur Wahlen (Alternativen, Schalter), keine Befehle, die etwas öffnen —
  im JavaDoc von `PageCommandSource` und in `app-shell.md`.
- **10, Fokus:** in `TLMenu.tsx` zuerst `[role="menuitem"][aria-current="true"]:not([disabled])`, sonst das bisherige
  Ziel; im MUI-Adapter ebenso und `firstItemId` (Tab-Stopp) auf die Alternative in Kraft. Anzupassende Tests:
  `TLMenu.test.tsx:173-185` und `:236-245`, `MuiMenuAdapter.test.tsx:340-349`.
- **10, Icon-Platz:** kein CSS — `.tl-icon-sm` gibt einem leeren `span` schon 1em (`base.css:202-211`). Über die
  Prop `leading` von `MenuItem`; Bedingung `items.some(i => !i.page && i.type === 'item' && i.icon && i.icon !== 'none')`.
  MUI: leeres `ListItemIcon`. Specimen `menu.spec.html:69-71` mit Icon-Einträgen und Wahlzeilen.
- **Texte nachziehen:** `menu.contract.md:23, 37, 50`; `app-shell.md:184, 190`; JavaDoc `TLMenu.tsx:19-22`,
  `MuiMenuAdapter.tsx:127-128, 143-144`, `ReactMenuControl:386-392`, `ContextMenuOpener:50-54`.
- **Abnahme:** Auslöser mit echtem Zeiger klicken, nicht per `element.click()` (der zählt als Tastatur).
