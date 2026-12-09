# Status

Nur der aktuelle Stand: was offen ist, worauf gewartet wird, wo es weitergeht. Erledigtes wird gestrichen, nicht
angehängt — die Geschichte steht in `git log` und bis 16.11. in `archive/status-verlauf-bis-2026-11-16.md`.
Entscheidungen stehen in `docs/skalen.md`, Befunde des UI-Durchgangs in `docs/ui-durchgang.md`.

Lagebild: http://localhost:8138/ (liest „## Gesamtplan“)

## Jetzt (Stand 09.12.)

**Offen auf unserer Seite** (Abgleich Gitea 04.12.; seit 24.11. gemergt: !2228, !2229, !2458, !2461, !2489, !2394,
!2419, !2515, !2557, dazu die Handy-Reihe !2546–!2550, !2569, !2588):

| PR | Ticket | Basis | Stand |
|---|---|---|---|
| !2579 | #30640 Benutzermenü ordnen: Kopf, Reihenfolge, System-Hinweis, Startseiten-Schalter (U90) | master | master mit !2655 (#30674, `useMenuPages`) gemergt und MUI-Kopf auf `sx` umgestellt (`d079d3dd12`), gepusht 07.12.; Build 2199 grün; **wartet auf bhu** (neu angefragt 07.12.) — Merge vor dem 15.12.; RequiresMigration (Reihenfolge aller Menüs, Menü-Adapter) |
| !2681 | #30734 TSX-Lint-Gate: kein Hex, keine Farbe über `style`, nur `tl-`-Klassen, kein SVG-Maß per Attribut; Restfunde behoben, Ausnahmen je Datei (nur schrumpfend) | master | gepusht 07.12., **wartet auf bhu** und Jenkins; NoPreview |
| !2708 | #30777 JobStatus nennt den Schritt einmal (U9) | master | gepusht 09.12., **wartet auf bhu** und Jenkins |
| !2709 | #30778 Kamera: kein Greif-Cursor am Kamera-Dialog (U8), `busy` am Button-Part statt `disabled` für elf Knöpfe (S1, Fokus bleibt), Dateiauswahl ohne Kamera | master | gepusht 09.12. (Nachschub Werteliste-Sperre), **wartet auf bhu** und Jenkins; RequiresMigration (eigene `Button`-Parts beachten `busy`) |
| — | #30232 Filter-Popover | — | Draft !2231 geschlossen 24.11., Branch bleibt; Umbau auf Bernhards Filtermodell (!2413), dann neuer PR von master |

**Nach den Merges der Handy-Reihe** in `skalen.md` nachtragen und dabei entscheiden: `env()` ohne Token (!2546),
Touch-Regel der Segmente (!2548). Lokaler Hilfsbranch `local/phone-test` (Demo 8094) kann weg, !2439/!2441 sind gemergt.

**Login:** Einstieg mit TL-Zeichen (PR 2) wartet auf Framework-Ticket #30388 (Auftritt der geladenen Seite, CC bhu),
Skizze `.superpowers/brainstorm/14150-1794476958/content/login-marke.html`.

**#30422 Anmeldestrecke** (angenommen 18.11.): Neubau als `<login-card>`, Folgeschritte und Fehler in der Karte,
`<form>` + `autocomplete`, Passkey-Autofill, alle Karten der Strecke (skalen 18.11.). Spec
`docs/superpowers/specs/2026-11-18-anmeldestrecke-design.md`, Skizze `.superpowers/brainstorm/30422-anmeldestrecke/`,
Fallkatalog `docs/migration/anmeldestrecke-bestand.md` (Worktree `tl8-wt-30422`, Branch `CWS/CWS_30422_login_flow`).
**Neubau wartet:** Hendrik klärt, wo die Anmeldung beim Kunden überhaupt zu sehen ist (SSO davor?); erst danach Plan
PR 0 + Plan-Review. **Kein Push, bevor Hendrik lokal getestet hat.** Der Reset-Code (#30424) ist mit Bernhards #30039 gelöst und als
Duplikat geschlossen (04.12.). Snackbar-Warteschlange als **#30452** (neue Meldung wartet hinter der alten).

**Lokal, ohne PR:** Grenztest C (#30325, Branch `CWS/CWS_30325_limits_test_customer_ui`, Worktree `tl8-wt-30325`):
MUI-Demo und Theme `weich`, Befunde U69–U83 in `docs/ui-durchgang.md`; Kommentar an Bernhard auf Trac #29650.

**Fremde PRs mit Bezug zum Design System** (offen): !2622 (#30666, `<data-grid>` löst `<kanban-board>` ab),
!2608 (#30622, React-Tabelle: Filter „Kein Wert“).

**Weiter — Hendrik wählt:**

1. Kleine Korrekturen U17, U22, U10 (Kalender-ARIA) — je eigener PR von master (U8, U9 in !2709/!2708; U11 war mit 5c erledigt).
2. U68 Theme-Eingabe prüft Nicht-Farbwerte nicht (Entscheidung); U84 Filter per Rechtsklick zurücksetzen (eigener PR).
3. U91 anonymer Info-Knopf öffnet „Über“ direkt (niedrige Priorität, nach !2579).

In der Hinterhand, kein Ticket: Datumsfeld zeigt `mm/dd/yyyy` nach Browsersprache (natives `input type=date`).

## Gesamtplan: alles, was bis zur Abnahme offen ist

Das Lagebild (http://localhost:8138/) liest diesen Abschnitt für Fortschritt und Gesamtkontext. Bei jeder Änderung des
Stands nachziehen. Quellen: Spec §4 und „Abnahme“, `skalen.md` „Welle 4“, `altlast.md`.

**Wellen** (Phase: master · PR · gebaut · geplant · offen; Teile = Komponenten laut Spec §4 und Schnitt, Gewicht im Fortschrittsbalken):

| Welle | Inhalt | Teile | Phase | Ticket |
|---|---|---|---|---|
| 0 | Paket: Primitive, Tokens, Base | 3 | master | #29617 |
| 1 | Button, ToggleButton, Pill, Avatar, Progress, Icon | 6 | master | #29617 |
| 2 | Formulare (Felder, Select, Checkbox, FormField, FormLayout …) | 11 | master | #29617 |
| 3a | Menü, Toolbar, Reiter, Breadcrumb, Popups, Ton folgt der Aktion | 5 | master | #29617 |
| 3b | Tabelle, Baum, Text (!1838, auf master 14.10.) | 3 | master | #29821 |
| 4a | Overlays: Dialog, DialogManager, Fenster, Drawer, Snackbar, NoticeBar, Overlay; mit der Spaltenwahl als Ebenen-Panel in !1852 (auf master 16.10.) | 7 | master | #29836, #29825 |
| 4b | Navigation: AppShell, AppBar, Sidebar (mobiler Drawer, Flyout), BottomBar; Q10–Q13, Leiste aus Q14 (!1906, auf master 16.10.) | 4 | master | #29866 |
| 4c | Behälter: Panel, SplitPanel, Card, Stack, Grid, DeckPane, TileStack, Inset, AdaptiveDetail, Accordion, Wizard, ViewError; Q3, Q7, Q8, Q13–Q23 (!1911, auf master) | 12 | master | #29870 |
| 5 | Calendar, ColorInput, IconSelect, Medien (Audio, Photo, PDF, Upload N3), Dashboard; fremde `tl…`-Stylesheets (`TLWysiwygEditor.css` u. a.), Ebene `layer-drag`, `drop-hint`; danach `tlReactControls.css` gelöscht (!1939, auf master 23.10., Merge `9f4da7c480`) | 8 | master | #29875 (5a), #29904 (5b), #29906 (5c), #29914 (5d) |

**Abnahme außerhalb der Wellen** (Spec „Abnahme“):

| Punkt | Teile | Phase | Wo |
|---|---|---|---|
| Kundenprojekt Stufe A in der Demo-App gezeigt (JSON mit Hausfarbe → `derive` → Gate grün → Kundenlook) | 1 | offen | Spec §3 |
| Themes in der Engine: `UIThemeService` setzt `data-tl-theme` statt `data-theme`, Demo zeigt ein Zweit-Theme (Paketseite fertig); vorher die Leser der XML-Werte auf `--tl-*` umstellen | 1 | offen | Spec §2, Trac #29909 |
| Tokens in Figma, Modi Hell/Dunkel, Blattnamen = Tokennamen | 1 | erledigt 17.11.; Komponenten laufend: Bibliothek Figma `02fjeGJYJVtkS13LqMk7G4` (Tokens, Icons auf Lucide 0.460.0, Button, Field, Form Field, Choice, Toggle, Select mit Chips, Pill, Badge, Alert mit Notice Bar und Snackbar, Tooltip, Progress mit Spinner, Divider, Avatar, Tabs, Breadcrumb, Card, Popover, Titlebar, Button Bar, Panel, Accordion, Dialog, Drawer, Menu, Toolbar, Floating Action, App Bar, Sidebar, Bottom Bar, Steps, Wizard, Table, Tree, List, Reorder List, Board, Calendar, Dashboard, Compact Field, Slider, Swatch, Picker, Color Picker, Icon Picker, File, Value List, Rich Text, Image Field, Text, Prose, Media, Overlay, Chart, Skeleton, Status, Job Status, App Shell, Layout (Stack, Inset, Item), Columns, Split mit Griff, Tile Stack, Adaptive Detail, Drag (Drop Target, Drop Hint), Slide, Login Form mit Login Card, Login Backdrop mit Halbton-Raster und Wortmarke; Schatten folgen dem Modus über Farbvariablen; Card-Kopf ist die Titlebar, Dashboard-Kacheln sind Panels mit Titlebar; keine abgelösten Kopien: Inhaltsbereiche sind Slots (Popover, Card, Panel, Dialog, Drawer, Accordion Section, Wizard, Toolbar), Select Popup, Menu und die Picker sind Popover-Instanzen, Calendar Month nutzt die Toolbar; Icon Picker und Chart zeigen Laden/leer/Fehler als Status; erledigte Steps tragen den Namen im freigegebenen Link-Button); Doku `r0LCAH2pa4nxcUU2JNkBZu` mit Skelett aller 69 Code-Komponenten, Seite „Status“ zeigt Stand je Komponente (25.11.: alle 69 gebaut und dokumentiert, jede Doku-Seite mit Abschnitt „Functions“ aus dem contract.md (Funktion, Auslöser, ● in Figma / ◐ teilweise / ○ nur im Code); Sammlungen als Slot: List, Sidebar, Select-Chips, Board Column, Tab Bar, Breadcrumb, Bottom Bar, Tree; Zweck der Bibliothek: Views bauen, die später in TL-Views übersetzt werden; Bewegung (Slide, Tile Stack, Halbton-Raster) nur als Standbild; eingeklappter Split zeigt den Knopf unter statt über dem Titel; offen: Image Field ohne ganzseitige Ansicht und Bild-Editor, Rich Text ohne Quelltext-Modus; Flächen folgen der Dichte nicht (`skalen.md` 24.11.), Scrollknöpfe der Tabs); Bibliothek vollständig (04.12.: Side Rail als 70. Komponente, ersetzt chat-rail), offen nur die genannten Abweichungen; Abgleich mit den View-Elementen in `docs/figma-view-abgleich.md` (Stand master 04.12.): Form, Form Group und Form Field mit Input-Slot und Lesewert (Field Value) gebaut 04.12.; für die Übersetzung fehlen vor allem Wurzeln als Slot (Table, Board; Accordion und Dashboard seit 04.12.) (App Shell, App Bar, Sidebar, Titlebar von Panel/Card/Dialog/Drawer, Dialog-Fuß und Popover Anchor mit Slots für alle Kinder-Container seit 04.12.); Doku-Instanzen am 26.11. alle auf die neueste Fassung umgehängt | Figma `02fje…` / `r0LC…` |
| TSX-Lint: kein Hex, kein `style={{ color }}`, nur `tl-`-Klassen; Restfunde `ColorPopup.tsx` `#000000`, Serverwert im Klassennamen `tl-{stack,columns,grid}--gap-${gap}` | 1 | PR !2681 (#30734), wartet auf Review | Spec §5 |

**Offen zu entscheiden** (Hendrik):

* Wo `derive` rechnet — Bauzeit, Browser oder Theme-Editor (Bernhards TL-Script-Einwand 25.09.; Empfehlung
  Theme-Editor; Übergabe `docs/uebergabe/`).
* Icon-Set: entschieden 17.11. — eigenes Set auf Lucide-Basis, gefüllt nur als Zustand (`skalen.md` „Icon-Set“).
  Erhebung in `docs/migration/icon-erhebung.md` (491 Glyphen, Lucide deckt fast alle). Kunden mit eigener
  Bibliothek (z. B. MB) berührt es nur über Theme-Schlüssel und `ThemeIcon`-Quellen. FA/BI verschwinden ganz (20.11.):
  Migration inkl. Modelldaten, danach Ratsche. Das Set ist die Basis für alle Icons, auch
  `tl-icon`-Font und PNG-Icons (20.11.). Schnitt entschieden (Bild-Erhebung in
  `docs/migration/`): tote Dateien vorgemerkt in #30478,
  !2442 geschlossen (23.11., bhu: Quellen der Legacy-Icons): die 210 Dateien sind nur vorgemerkt, Prüfung nach Abschalten der Legacy-Oberfläche (`bild-erhebung.md` §2); Font und Spinner-GIFs fallen. Strichstärke 2 px (20.11.). **Weg (26.11.), nur React:** Schritt 1 stellt jeden Verweis
  auf `tl:`-Namen um (Modelldaten einmal migriert; der Server löst die Namen über eine Tabelle zum alten Bild auf),
  Schritt 2 lässt React das Sprite zeichnen, die Tabelle fällt mit Classic. Im Code geprüft: Die Auflösung liegt auf dem
  Server, für `tl:` braucht `ThemeImage` einen neuen Zweig, rund 70 Icons legt React selbst fest, und die Icon-Auswahl (Classic und React, `IconInputControl.Config`) muss in Schritt 1 nur noch `tl:`-Namen anbieten. Kein FA-Zwischenschritt.
  Zählung „was kommt in React an“ in `docs/migration/react-icon-zaehlung.md` (26.11.). Offen: 124 unsichere Dateien, Startliste.
* Kunden-Typografie, wenn ein Kunde die Schrift tauscht: offen sind die Metrik-Normalisierung im `@font-face`, der Rückfall
  ohne `tnum` und die Prüfung eines Kundenthemes (Schrift, Schnitte, `tnum`, Zeichensatz). Dringend erst mit dem ersten Kunden.

**Nebenstränge** (ohne eigene Welle):

* #29826 „Ziehen sichtbar machen“ nach Merge von !1825; #29828 Tabellenzustand mit Bernhard; #29827 Spaltengruppen
  und Pivot bei Bernhard.
* Token-Mapper (Browserwerkzeug für Kunden-Styleguides, Spec §3). Das Paket baut seit 02.11. als Engine-Modul mit
  Maven (#30098); offen: Chrome auf dem Jenkins-Knoten, dann `test:dom` in `npm test`.
* Kleinpunkte je Welle: `altlast.md` „Offen für spätere Wellen und Pakete“ und „Offen nach 3b“.

## Offene Fäden

* **Gantt und Flow nativ neu bauen** (Hendrik, 23.10.) statt SVG über den GWT-Client — eigenes Projekt, Bernhard
  gehört an den Tisch; bis dahin nur funktionale Fixes (U24).
* **Wo `derive` rechnet** und wie veraltete Kundenthemes erkannt werden — Trac #29909. Anlass neu: !2483 (jhu) lässt
  XML-Werte von `UIThemeService` gegen `tokens.css` gewinnen; !2483 am 01.12. ohne Merge geschlossen. Vorlage für das Gespräch mit Bernhard:
  `docs/analyse/2026-12-01-29909-entscheidungsvorlage.md` (eine Frage: Theme zur Laufzeit ändern?).
  Die XML-Werte sind nicht tot (Suche 01.12.): Chat, AI-Demo-Kopf, Wysiwyg, `tlReactBase.css` und `theme-tokens.md`
  lesen sie — vor `data-tl-theme` steht ihre Umstellung auf `--tl-*`. Glas-Effekte (`background-image`, `surface-blur`,
  `shadow-glow`) haben keine Rolle im Paket (Frage 6 der Vorlage). Gespräch mit Bernhard vor dem 15.12.
* **Spaltenfilter:** keine neue Gestaltung, bis Bernhard die Semantik entscheidet (U64).

## Verweise

| Was | Wo |
|---|---|
| Spec | `docs/superpowers/specs/2026-09-17-design-system-neuaufbau-design.md` (dazu `2026-09-25-derive-design.md`, `2026-09-25-ui-paket-design.md`) |
| Entscheidungen | `docs/skalen.md` |
| UI-Durchgang | `docs/ui-durchgang.md` |
| Arbeitsliste Wellen | `docs/migration/altlast.md` |
| Pläne | `docs/superpowers/plans/` |
| Werkzeuge | `CLAUDE.md`, Engine-Modul `tl-design-system/` |
| Issues | https://git.top-logic.com/TopLogic/tl-design-system/issues |
