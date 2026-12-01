# Plan U90: Benutzermenü – Ordnung, Kopf, System-Theme, Startseite als Schalter

Spec: `docs/superpowers/specs/2026-12-01-u90-benutzermenue-ordnung-design.md`. Engine-Worktree
`_Working-Tree/tl8-wt-u90`, lokaler Branch `u90-benutzermenue` ab `CWS/CWS_30616_user_menu_pages` (eb182a0505).
Commits `Ticket #TBD-U90: …` (englisch). Kein Push.

Module: LR = `com.top_logic.layout.react`, LV = `com.top_logic.layout.view`, MUI = `com.top_logic.layout.react.mui`,
DS = `tl-design-system`.

## Aufgabe 1 – Reihenfolge der Beiträge

- `LV/…/element/AbstractMenuElement.java` (Aufbau der `contributions`, ~:277–299): erst `_commandSources` (mit
  `<page>` wie heute), dann `_groups`, zuletzt die Befehle des Elements (`menuCommands(commandModels)`). JavaDoc
  (:106, :185) nachziehen.
- `ContextMenuOpener.assemble` braucht keine Änderung (behandelt jede Reihenfolge; Seiten müssen zusammenhängen –
  bleibt so). Prüfen: Trenner zwischen Seitenblock und folgender Gruppe entsteht (Regel :263–270).
- Test `TestPageCommandSource`: neuer Fall mit `<commands>`, einer Gruppe und zwei Seiten → Form
  `page…, ---, group-entries, ---, command`.
- `user-menu.view.xml`: Kommentare „Leaving comes first“ (:89–94, :104–107) umschreiben: Abmelden steht zuletzt.
- Fertig: `mvn -pl LV test -DskipTests=false` grün.

## Aufgabe 2 – Vertrag: `identity`, `description`, `descriptionDark`

- `LR/…/state/state.proto`, `MenuState.Entry`: Typ `identity` (Doc: Kopf mit Identität, `label` = Name, `value` =
  Login, nicht wählbar, nur erste Ebene). Felder `description` und `descriptionDark` (Doc: zweite Zeile;
  `descriptionDark` gilt statt `description`, solange die Seite dunkel ist). Feld-Links mit Proto-Namen.
  Erzeugte `MenuState*.java` und `react-src/state/control-state.ts` durch den Build, nicht von Hand.
- `ReactMenuControl.MenuEntry`: `EntryType.IDENTITY`; Komponenten `description`, `descriptionDark` (Record erweitern,
  vorhandene Konstruktoren delegieren mit `null`); Fabrik `MenuEntry.identity(String name, String login)`;
  `withDescription(String light, String dark)`. Serialisierung `updateItems` (:72ff.): `identity` sendet `label`,
  `value` (nur wenn ≠ label und nicht leer); `item` sendet `description`/`descriptionDark`, wenn gesetzt.
  `handleSelectItem` lehnt `identity` ab wie `page` (vorhandene Regel: nur ITEM-IDs; `identity` hat keine ID).
- `CommandModel`: `default String getDescription() { return null; }`, `default String getDescriptionDark() { return
  getDescription(); }` mit JavaDoc. `SimpleCommandModel`: Setter `setDescription(String light, String dark)`.
- `ContextMenuOpener.appendCliqued`: `description`/`descriptionDark` des Modells übernehmen (nur wenn gesetzt).
- Tests: `TestControlStateSchema` (identity mit/ohne value; item mit description), `TestReactMenuControl`
  (identity nicht wählbar).

## Aufgabe 3 – Kopf aus Kanälen

- `AbstractMenuElement.Config`: `identity-name`, `identity-login` (je `ChannelRef`, optional, Muster wie andere
  Kanal-Properties im Paket). Ohne `identity-name` kein Kopf.
- Der Kopf wird **beim Öffnen** gelesen (Werte der Kanäle können sich ändern): `ContextMenuOpener` bekommt einen
  optionalen `Supplier<MenuEntry>` als Kopf (z. B. neues Feld in `Targeted` oder Überladung von `open`; die Stelle,
  an der `AbstractMenuElement`/`MenuRegionControl` öffnet, entscheidet). `assemble` setzt ihn vor alle Einträge,
  danach einen Trenner, wenn weitere Einträge folgen. Name = `MetaLabelProvider.INSTANCE.getLabel(wert)` wie
  `AvatarElement` (~:131), Login als String.
- `user-menu.view.xml`: Kanal `accountLogin` (`derived-channel`, `currentUser().get(`tl.accounts:Person#name`)`),
  `<menu id="account-menu" identity-name="accountName" identity-login="accountLogin">`.
- Tests: `TestContextMenuOpener` (Kopf zuerst, Trenner, ohne Kopf unverändert), `TestPageCommandSource` oder neuer
  Test über eine `<menu>`-Konfiguration mit `identity-name`.

## Aufgabe 4 – System-Theme abgehoben

- `ThemeCommands.getCommands`: Themes `setClique("themes")`, „System“ ohne Clique (Sortierung null → "" vor
  "themes", Trenner dazwischen). „System“: `setDescription(light, dark)` mit neuen `I18NConstants`
  `THEME_FOLLOW_SYSTEM_DESCRIPTION__THEME` („Follows the operating system · {0}“ / de „Folgt dem Betriebssystem ·
  {0}“), `{0}` = Label von `getSystemTheme(LIGHT)` bzw. `(DARK)` (Methoden in `UIThemeService` prüfen, ~:439, :534).
- Test: `TestContextMenuOpener` oder eigener Test für `ThemeCommands` nur, wo ohne Theme-Service-Aufbau möglich;
  sonst über die Form im Opener mit einem Fake-Modell mit Clique.

## Aufgabe 5 – Client und Paket

- `react-src/bridge/menu.tsx`: `MenuItem` bekommt `description?: string`: zweite Zeile
  `<span class="tl-menu__description tl-type-caption" id=…>` unter dem Label, `aria-describedby` am Eintrag.
  Neue Komponente `MenuIdentity({name, login})`: `div.tl-menu__identity` `role="presentation"`, Avatar über
  `usePart('Avatar')` mit `{name, size: 'medium'}`, Name `tl-type-label`, Login `tl-type-caption`.
- `TLMenu.tsx`: `identity` → `MenuIdentity` (nur erste Ebene, nie Fokusziel – die Fokusliste nimmt nur
  `menuitem*`); `description` nach Modus: `descriptionDark` bei `data-tl-mode="dark"` – den Modus über den
  vorhandenen Weg lesen (`bridge/theme-mode.ts`; reagiert auf Wechsel; sonst `MutationObserver` auf
  `document.documentElement` `data-tl-mode` in einem kleinen Hook neben theme-mode.ts).
- `MuiMenuAdapter.tsx`: `identity` als nicht fokussierbare Kopfzeile mit MUI `Avatar` (Initialen wie
  `MuiAvatarAdapter`) und zwei `Typography`; `description` als `secondary` von `ListItemText`.
- DS `menu/menu.css`: `.tl-menu__identity` (Raster Avatar | Name/Login, Innenabstand wie `.tl-menu__item`, nur
  Tokens), `.tl-menu__description` (Farbe `--tl-text-secondary`, unter dem Label, eingerückt bündig mit dem Label).
  `menu.contract.md` (Eintragstypen :14, Kopf, Beschreibung), `menu.spec.html` (Benutzermenü mit Kopf, Theme-Seite
  mit Trenner und Hinweis). `tools/lint-css.mjs` gegen neue Modifier prüfen (Liste der erlaubten Element-/Modifier-
  Namen, falls vorhanden – wie bei `nav`/`back` in #30616 ergänzt). DOM-Gate `test/menu-dom.test.mjs`: Kopf-Name
  bündig mit den Labels, Hinweis unter dem Label, Kopf kein Fokusziel.
- Vitest: TLMenu (Kopf gezeichnet, nicht fokussierbar, ArrowDown überspringt ihn; description hell/dunkel nach
  `data-tl-mode`), MuiMenuAdapter (dasselbe).
- Fertig: `npm test`, `npm run test:dom`, `node tools/lint-css.mjs`; Maven LR, MUI mit Tests.

## Aufgabe 6 – Startseite als Schalter, Zurücksetzen im Dialog, Menü-View

- Neue Quelle `LV/…/command/StartPageCommands.java` (`@TagName("start-page-commands")`, `@InApp`, Muster
  `TableViewCommands` :71–86): ein `SimpleCommandModel` „Start on this page“ (vorhandenes Label der Gruppe
  wiederverwenden, sonst `I18NConstants`), Icon `css:bi bi-pin-angle`, `setToggle(true)`, `setActive(() ->
  url.equals(StartPage.get()))` mit `url` = `context.getRouteManager().currentUrl()` beim Lesen; Ausführen:
  speichern oder vergessen wie `RememberStartPageAction`, ohne Info. Sichtbar nur, wenn die Seite eine Adresse hat.
  Quelle ohne Label (kein Gruppenkopf).
- `user-menu.view.xml`: `<command-sources>`: die drei `<page>`, dann `<start-page-commands/>`. Gruppe „account“:
  Einstellungen, Meine letzten Änderungen, Sitzungsprotokoll (Startseite und Zurücksetzen raus). Abmelden bleibt in
  `<commands>`.
- `settings-tabs.view.xml`, Reiter `account`: Abschnitt „Persönliche Einstellungen“ am Ende, außerhalb des
  Formulars, wie die Abschnitte unter `security` (Überschrift, ein Satz „Verwirft Theme, Spaltenbreiten und alles
  weitere Angepasste.“, Knopf „Persönliche Einstellungen zurücksetzen“ mit dem vorhandenen `<confirm>` und
  `<reset-personal-configuration/>`).
- Tests: `StartPageCommands` (an, wenn gleich; Klick speichert/vergisst; keine Adresse → nichts),
  `TestLoadViews` grün.
- `check-messages-en.sh` (Projekt-Repo) mit `TL_WORKTREE`, `messages_de` nachziehen.

## Aufgabe 7 – Doku im Engine-Repo

- `LV/…/tl-docs/view-layer/app-shell.md` §„The account menu“: Reihenfolge, Kopf (`identity-name`,
  `identity-login`), Startseiten-Schalter, Zurücksetzen im Dialog; `overlays.md`, wenn es die Reihenfolge erwähnt.

## Abschluss

Sichtprüfung (Orchestrator): Demo, Ziel-Reihenfolge, Kopf (Giulia Ferrante / root), Theme-Seite hell und dunkel
(OS-Modus umschalten), Startseiten-Schalter nach Navigation, Zurücksetzen im Dialog, 812 px, kompakt. Danach Ticket.

## Korrekturen aus dem Plan-Review (01.12.) – gelten vor den Aufgaben oben

1. **Hinweis hell/dunkel nach dem Betriebssystem, nicht nach `data-tl-mode`** (Blocker): `data-tl-mode` ist der
   Modus des greifenden Themes; wer „Dunkel“ gewählt hat, sähe „System · Dunkel“ auch bei hellem OS. Der Client
   entscheidet mit `matchMedia('(prefers-color-scheme: dark)')` samt Change-Listener (Vorbild
   `bridge/display-class.ts:30`; Test-Stub wie `TLLoginBackdrop.test.tsx:74`), in TLMenu und MUI. Proto-Doc:
   `descriptionDark` gilt, solange das Betriebssystem Dunkel bevorzugt. Gesendet nur, wenn ≠ `description`.
2. **Kopf überlebt die Neuzusammenstellung:** `ContextMenuOpener.open(…, Supplier<MenuEntry> header, closed)` –
   `_header` in `activate` merken, in `close`/`handleClose` löschen, bei `keepsMenuOpen` in `handleSelect` (:412)
   mitgeben. `MenuRegionControl` bekommt ihn als Konstruktor-Parameter (einziger Aufrufer
   `AbstractMenuElement:302`). `Targeted` bleibt unverändert (6 Aufrufer). Kopf vor der Schleife oder nach dem
   Nachtragen der Seitenwerte einsetzen (`pageRows` hält Indizes, :300/:317). Test: Kopf nach Schalter-Wahl noch da.
3. **`MenuEntry`:** der 14-Komponenten-Konstruktor ist kanonisch; `onPage` und `withDescription` kopieren alle
   Felder (heute verliert `onPage` neue Felder – „System“ steht auf einer Seite).
4. **Typo:** `tl-type-caption` gibt es nicht. Zweite Zeile und Login: `tl-type-label` mit `--tl-text-secondary`
   (wie `TLDataList:185/187`, `list.css:187`); Name im Kopf `tl-type-body-strong`.
5. **Kopf-Ausrichtung (entschieden):** Avatar `medium` bleibt; der Kopf ist ein eigener Block, sein Name fluchtet
   nicht mit den Labels. DOM-Gate stattdessen: linke Kante des Avatars bündig mit der linken Kante der Icons.
6. **Beschreibung im DOM:** nur wenn vorhanden ein Wrapper `span.tl-menu__text` (Spalte: Label, darunter
   `span.tl-menu__description`), sonst unverändertes Markup (`TLMenu.test.tsx:142/211` vergleichen innerHTML).
   Beschreibung `aria-hidden="true"` mit `id` aus `useId()`, am Eintrag `aria-describedby`. Kopf-Avatar
   `decorative`. Kopf ohne `id`: TLMenu-Key aus dem Index.
7. **MUI-Kopf-Avatar über `usePart('Avatar')`** (wie `choice.tsx:35`), keine eigene Initialen-Logik.
8. **`TestThemeCommands`** mit `UIThemeService.Module` (Muster `TestForwardToView:297`, `TestUIThemeService`):
   System ohne Clique mit Beschreibung (beide Labels), Themes mit Clique `themes`.
9. **Startseite:** neuer `I18NConstants`-Schlüssel für „Start on this page“ (heute nur inline im View).
   `setActive` und `setVisible` lesen `context.getRouteManager().currentUrl()` im Lieferanten (`getCommands` läuft
   einmal je Rendering). Test nach `TestTableViewCommands` (`ThreadContext.inSystemContext`, `DefaultReactContext`,
   `RouteManager.setPagePath`).
10. **Paket:** `test/contracts.test.mjs` verlangt jedes von `menu.css` gelesene Token in der Token-Tabelle von
    `menu.contract.md` – Zeilen für Kopf und Beschreibung. `__identity`, `__description`, `__text` sind Elemente,
    keine Modifier: kein Eintrag in `ELEMENT_MODIFIERS`.
11. **Icons auf Seiten:** Regel 6 gilt für die erste Ebene; eine Seite, deren Einträge keine Icons haben
    (Darstellung), bleibt ohne – gewollt.
12. **settings-tabs.view.xml:** Kopfkommentar (:17–19) nachziehen; der Abschnitt bekommt eigenes `<inset>`
    (Muster :143). Ungespeicherte Formular-Änderungen gehen beim Zurücksetzen verloren (`rebuildWindows`) – in der
    Sichtprüfung prüfen, im Bestätigungstext nichts versprechen.
13. **Bauen:** je Aufgabe `mvn -B install -DskipTests=false -pl <module>` (erzeugt `messages_en`, LV braucht LR
    installiert); jeder Commit trägt die erzeugten Dateien. Zeilenhinweis Trenner-Regel: `ContextMenuOpener:284–289`.
14. **Doku im Design-System-Repo** (`skalen.md`, `ui-durchgang.md`, `STATUS.md`) macht der Orchestrator.
