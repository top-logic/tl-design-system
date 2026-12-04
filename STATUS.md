# Status

Nur der aktuelle Stand: was offen ist, worauf gewartet wird, wo es weitergeht. Erledigtes wird gestrichen, nicht
angehängt — die Geschichte steht in `git log` und bis 16.11. in `archive/status-verlauf-bis-2026-11-16.md`.
Entscheidungen stehen in `docs/skalen.md`, Befunde des UI-Durchgangs in `docs/ui-durchgang.md`.

Lagebild: http://localhost:8138/ (liest „## Gesamtplan“)

## Jetzt (Stand 20.11.)

**Auf master seit 16.11.:** !2276 (#30296 Login-Formular), !2206 (#30228 Spaltenausrichtung); 17.11. !2207 (#30229
Gruppenwert läuft über), !2208 (#30230 Filtervorgaben „+ n weitere“), !2371 (#30383 Felder der bearbeiteten Zeile);
18.11. !2275 (#30294 Login-Hintergrund). Einstieg mit TL-Zeichen (PR 2) wartet auf
Framework-Ticket #30388 (Auftritt der geladenen Seite, CC bhu), Skizze `.superpowers/brainstorm/14150-1794476958/content/login-marke.html`.

**Offen auf unserer Seite** (Abgleich Gitea 24.11.; am 23.11. gemergt: !2226, !2227, !2394, !2419, !2439, !2441):

| PR | Ticket | Basis | Stand |
|---|---|---|---|
| !2228 | #30234 Spaltenwahl | master | Build 1725 grün (23.11., Bernhard hat master gemergt), bhu-Anfrage vom 10.11. — **zuerst** |
| !2229 | #30235 Kopf über die Freeze-Linie | !2228 | Basis gemergt (e968499fa8), gepusht 24.11., bhu angefragt |
| !2515 | #30506 Menüschalter „Tabellen“ | master | !2230 gemergt, Bernhard hat master nachgezogen (cc077d3579, Konflikt `isToggle()` nur JavaDoc); Build 1886 grün; 30.11. auf Docker (docker:8004, Deploy 1904) geprüft: beide Schalter per Maus und Tastatur, ohne Reload in allen Tabellen, bleibt nach Reload, hell/dunkel; bhu angefragt 27.11.; Merge mit master (55 Commits voraus) konfliktfrei |
| !2557 | #30616 Benutzermenü: Wahlzeilen mit Wert, Seiten (U88) | master | !2515 gemergt 30.11. (bhu: „Theme-Einstellungen irgendwann in ein Untermenü?“ – ist !2557); Build 1964 grün; bhu REQUEST_CHANGES 30.11. (leerer Icon-Platz „hässlich“) → Wahlzeilen tragen Icons (`<page image>`), dabei Fehler behoben: Seitenzeile schickte ihr Icon nicht; gepusht 01.12., `jenkins` + bhu neu angefragt, Ticketbeschreibung nachgezogen; RequiresMigration (Menü-Adapter) |
| !2579 | #30640 Benutzermenü ordnen: Kopf, Reihenfolge, System-Hinweis, Startseiten-Schalter (U90) | !2557 | abgenommen 01.12. (Hendrik, Zurücksetzen mit Startseite ausprobiert); Spec/Plan `docs/superpowers/*/2026-12-01-u90-*`; gepusht 01.12. (`CWS/CWS_30640_user_menu_order` in `tl8-wt-u90`), bhu angefragt; kein `jenkins`, solange die Basis CWS ist; RequiresMigration (Reihenfolge aller Menüs, Menü-Adapter) – bhu entscheidet über die neue Reihenfolge |
| — | #30232 Filter-Popover | — | Draft !2231 geschlossen 24.11. (Kette zu tief), Branch bleibt; Umbau auf Bernhards Filtermodell (!2413), dann neuer PR von master |
| !2458 | #30502 `radius-mark` | master | bhu + `jenkins` angefragt 23.11., mit Vorschau |
| !2461 | #30507 Tabelle ohne Schatten | master | offen, Merge mit master konfliktfrei (24.11.) |
| !2489 | #30528 Icon-Knöpfe | master | offen seit 24.11., Merge mit master konfliktfrei |

**#30422 Anmeldestrecke** (angenommen 18.11.): Neubau als `<login-card>`, Folgeschritte und Fehler in der Karte,
`<form>` + `autocomplete`, Passkey-Autofill, alle Karten der Strecke (skalen 18.11.). Spec
`docs/superpowers/specs/2026-11-18-anmeldestrecke-design.md`, Skizze `.superpowers/brainstorm/30422-anmeldestrecke/`.
19.11.: alle Vorgänge live durchgespielt (Instanz 8092 aus Worktree `tl8-wt-30422`, Branch
`CWS/CWS_30422_login_flow`, Mail-Fänger im Scratchpad), Fallkatalog `docs/migration/anmeldestrecke-bestand.md`,
16 moderne Funktionen entschieden, Schnitt 0–4 in der Spec. **Neubau wartet** (20.11.): Hendrik klärt, wo die
Anmeldung beim Kunden überhaupt zu sehen ist (SSO davor?); erst danach Plan PR 0 + Plan-Review. **Kein Push, bevor
Hendrik lokal getestet hat** (gilt auch für #30424). Abgespalten **#30424** (Reset-Code unbegrenzt, keine Bremse;
Worktree `tl8-wt-30424`, lokaler Commit `5772c78930` ist falsch und wird ersetzt: Versuchsgrenze + Bremse).
Snackbar-Warteschlange als **#30452** (neue Meldung wartet hinter der alten).
Vorgezogen fürs Handy (skalen 20.11.), beide auf master-Basis, `bhu` + `jenkins` angefragt:
**!2439** (#30476, Karte schneidet bei 375 px nicht mehr ab) und **!2441** (#30477, kein Zoom ins Feld auf dem iPhone,
dort bestätigt). Lokaler Hilfsbranch `local/phone-test` (beide Fixes, Demo 8094) nach dem Merge löschen.

**Kette UI-Durchgang** (nur die zwei untersten Ebenen haben Build und Review, Ketten höchstens 2–3 PRs; 24.11. auf !2228 ← !2229 ← !2230 gekürzt, kein neuer PR auf der Kette, bevor die unteren gemergt sind):
!2207 (#30229) → !2208 (#30230) → !2226 (#30236) → !2227 (#30102) → !2228 (#30234) → !2229 (#30235) →
!2230 (#30233) → !2231 (#30232, Draft). Rückt nach jedem Merge zwei Ebenen nach. Vor jeder Arbeit dort pullen
— Bernhard merged master selbst hinein. !2014 (16.11.) und !2149 (20.11.) geschlossen, ihr Inhalt steckt in der Kette.
!2226: bhu-Review 18.11. (Zebrastreifen nicht das Wichtigste) → Spaltenwahl zuerst im Popover, Startfokus darauf
(ac7b59ca68, master gemergt cf5fe2cc0e), gepusht 19.11., jenkins + bhu angefragt; Worktree `tl8-wt-30236`.
Stapel !2227–!2231 am 19.11. lokal nachgezogen (Worktree `tl8-wt-30102`, Branches 30102_menus, 30234, 30235,
30233, 30232; master über !2226 mit drin). Ab !2228 Seiten getauscht (Plan `docs/superpowers/plans/2026-11-19-ansicht-seiten-tauschen.md`):
Zahnrad „Spalten“ öffnet die Spaltenliste, Fuß „Spalten zurücksetzen“ + „Ansicht ›“, dahinter Dichte/Streifen/Linien; „n von m“ entfernt.
!2227 bekommt die Einrückung der Schalter zurück (Menü-TSX kommt erst mit !2228). Sichtprüfung 8093 (Demo vom 30232-Stand) ohne Bruch.
20.11.: Bernhard hat master in !2226 gemergt und Icons an den Befehlen verlangt; Hendrik: Plus/Minus statt Plus/Auge (skalen.md,
Abschnitt 19./20.11.). Alle sechs Branches gepusht 20.11. (!2226 b225806444 … !2231 436dcc4275), PR-Texte !2226–!2228, Trac
#30234/#30236 nachgezogen; !2226: Kommentar, jenkins + bhu angefragt; !2227: bhu angefragt.
„eye“ → `tl-reorder-list__visibility` lokal (30234 e0e1d4ddfd … 30232 be451b3ae9), Sichtprüfung 8093 ok (Minus/Plus, Icons, hell/dunkel);
mui-`tsc`-Fehler aus master an Bernhard (Trac #30415). Eine Breite für beide Seiten (Token `size-popover-view` = 24rem,
30234 534c6037d6 … 30232 125bfdc560), an der Demo 384/384 px. Alle vier gepusht 20.11. **Nächster Schritt:** Reviews von Bernhard abwarten (!2226 zuerst).
23.11.: bhu-Review !2230 (18.11., Ansicht wirkt auf alle Tabellen → persönliche Einstellungen) umgesetzt: Dichte, Zebra, Linien ins
Benutzermenü, Popover nur Spalten (Plan `docs/superpowers/plans/2026-11-23-ansicht-ins-benutzermenue.md`, skalen 23.11.).
**Geschnitten** (neue Menüs nur als eigener, auf Docker geprüfter PR): 30233 (ad89be44f0 … 7e52647335, Gates grün) = Speichern je Person,
Popover nur Spalten, keine Tabellendichte; **neu #30506**, Branch `CWS/CWS_30506_ui_pass_2_table_look_menu` (afabcdb0cb,
04aeb7b414) = Menüeintrag als Schalter + Gruppe „Tabellen“, zwischen !2230 und !2231; 30232 = Merge ea6fbe0807 (baumgleich
mit dem geprüften Stand, Sichtprüfung 8093 ok). Gepusht 24.11. nach den Gates, PR !2491 für #30506; #30506 erst
nach Docker-Durchklicken an Bernhard. (Hinweis an !2226 entfällt, gemergt 23.11.)
24.11.: Gates auf dem Merge-Stand grün (30235 und 30506: npm test 772, test:dom 31, lint-css, Vitest, typecheck, Maven, check-messages-en;
rot nur DB-Backend-Tests in `com.top_logic` ohne Datenbank, Tabellentests dort 173 grün), 30235 → 30233 → 30506 gepusht, alle drei
mergeable. Neuer master (24.11., #30503, #30463, Renovate) berührt die Kette nicht, nicht nachgezogen. **Nächster Schritt:**
Reviews abwarten (!2228 zuerst); nach jedem Merge Basis prüfen, `jenkins` erst, wenn ein PR auf master zeigt.

**Lokal, ohne PR:** Grenztest C (#30325, Branch `CWS/CWS_30325_limits_test_customer_ui`, Worktree `tl8-wt-30325`):
MUI-Demo und Theme `weich`, Befunde U69–U83 in `docs/ui-durchgang.md`; Kommentar an Bernhard auf Trac #29650.

**#30383 Felder in der bearbeiteten Tabellenzeile** (tri, Hendrik zugeteilt): entschieden 17.11. (`skalen.md`
„Felder in der bearbeiteten Tabellenzeile“) — Feld wie im Formular, 28/24 px, Rahmen grau, Auswahl bleibt blau, Stern
im Spaltenkopf. `border-emphasis` dunkel → `gray-36`. Spec `docs/superpowers/specs/2026-11-17-row-edit-felder-design.md`;
PR 1 (Paket) **!2371** (gemergt 17.11.;
an der Instanz geprüft: Tabelle, Baumtabelle, Formular dunkel, normal und kompakt). PR 2 **!2394** (Ticket #30391, `CWS/CWS_30391_row_edit_required`, Basis master seit Merge von !2371; Ecke unter Fokusring 811382ec2d, master gemergt 673a67905d, Ecke am kompakten Feld (data-tl-state~="required") 7dbbbc35d0, Ticket- und PR-Text nachgezogen, bhu und jenkins angefragt 19.11.; bhu hat master hineingemergt (fb8d7fe484), Build 1655 grün; offen: tri-Review und bhu-Approval des neuen Stands): Stern im Kopf nur für „immer Pflicht“, dazu
Ecke im Feld für jede Pflicht der Zeile (Z3, 3:1 als Symbol); Plan `docs/superpowers/plans/2026-11-17-row-edit-felder-pr2.md`,
Plan-Review eingearbeitet, bereit zur Umsetzung. PR 1 dazu: Fokusring der Fehlermarke innen, Öffner des
kompakten Felds kürzer (d4750e539f). U85 (Zebra-Hover) gehört zu !2226.
Folge **#30454** (angelegt 19.11.): kompaktes Pflichtfeld in der Zeile für Screenreader stumm (nur Ecke, `role=group`
erlaubt kein `aria-required`) — Öffner nennt bei Pflicht „(Pflicht)“; **!2419** (`CWS/CWS_30454_compact_field_required_label`, Basis `CWS/CWS_30391_row_edit_required`, bhu angefragt 19.11.). **Nach Merge von !2394:** Basis von !2419 auf master prüfen, dann `jenkins` (kein `NoPreview`, Beschriftung sichtbar).

**#30528 Icon-Knöpfe** (23.11., Anlass bhu auf !2461): Audit aller Ansichten, Regel nachgezogen (`skalen.md` 23.11.),
Plan `docs/superpowers/plans/2026-11-23-icon-knoepfe.md` mit Plan-Review. Branch `CWS/CWS_30528_icon_button_size`
(Worktree `tl8-wt-30528`, 8 Commits bis `32d7616bc0`; Zeilenregel für alle Tabellen, Medienknöpfe ausgenommen), Gates grün, Sichtprüfung Demo 8095; **wartet auf Push und PR**.
Spaltenwahl `sm` als U89 an den Stapel.

**Weiter — Hendrik wählt:**

1. **#30502 U69 `radius-mark`** (23.11.): Checkbox-Ecke `min(radius-sm, radius-mark)`, `radius-mark` = `bevel-1`, Formbefund in `derive`; Branch
   `CWS/CWS_30502_checkbox_radius_mark` (Worktree `tl8-wt-30502`) lokal committet, Gates grün, Sichtprüfung im Specimen
   ok. Plan `docs/superpowers/plans/2026-11-23-radius-mark.md` mit Plan-Review, Code-Review `derive` eingearbeitet
   (`f3759f7c14`). Gepusht 23.11., **!2458** (Basis master, Label `design-system`); bhu wollte Vorschau → `NoPreview` raus, `jenkins` + bhu neu angefragt 23.11. (Standard-Theme zeigt keinen Unterschied, Vorher/Nachher-Bild mit weichem Theme für bhu).
2. Kleine Korrekturen U8, U9, U11, U17, U22, U10 (Kalender-ARIA) — je eigener PR von master.
3. U68 Theme-Eingabe prüft Nicht-Farbwerte nicht (Entscheidung); U84 Filter per Rechtsklick zurücksetzen (eigener PR).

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
| Themes in der Engine: `UIThemeService` setzt `data-tl-theme` statt `data-theme`, Demo zeigt ein Zweit-Theme (Paketseite fertig) | 1 | offen | Spec §2, Trac #29909 |
| Tokens in Figma, Modi Hell/Dunkel, Blattnamen = Tokennamen | 1 | erledigt 17.11.; Komponenten laufend: Bibliothek Figma `02fjeGJYJVtkS13LqMk7G4` (Tokens, Icons auf Lucide 0.460.0, Button, Field, Form Field, Choice, Toggle, Select mit Chips, Pill, Badge, Alert mit Notice Bar und Snackbar, Tooltip, Progress mit Spinner, Divider, Avatar, Tabs, Breadcrumb, Card, Popover, Titlebar, Button Bar, Panel, Accordion, Dialog, Drawer, Menu, Toolbar, Floating Action, App Bar, Sidebar, Bottom Bar, Steps, Wizard, Table, Tree, List, Reorder List, Board, Calendar, Dashboard, Compact Field, Slider, Swatch, Picker, Color Picker, Icon Picker, File, Value List, Rich Text, Image Field, Text, Prose, Media, Overlay, Chart, Skeleton, Status, Job Status, App Shell, Layout (Stack, Inset, Item), Columns, Split mit Griff, Tile Stack, Adaptive Detail, Drag (Drop Target, Drop Hint), Slide, Login Form mit Login Card, Login Backdrop mit Halbton-Raster und Wortmarke; Schatten folgen dem Modus über Farbvariablen; Card-Kopf ist die Titlebar, Dashboard-Kacheln sind Panels mit Titlebar; keine abgelösten Kopien: Inhaltsbereiche sind Slots (Popover, Card, Panel, Dialog, Drawer, Accordion Section, Wizard, Toolbar), Select Popup, Menu und die Picker sind Popover-Instanzen, Calendar Month nutzt die Toolbar; Icon Picker und Chart zeigen Laden/leer/Fehler als Status; erledigte Steps tragen den Namen im freigegebenen Link-Button); Doku `r0LCAH2pa4nxcUU2JNkBZu` mit Skelett aller 69 Code-Komponenten, Seite „Status“ zeigt Stand je Komponente (25.11.: alle 69 gebaut und dokumentiert, jede Doku-Seite mit Abschnitt „Functions“ aus dem contract.md (Funktion, Auslöser, ● in Figma / ◐ teilweise / ○ nur im Code); Sammlungen als Slot: List, Sidebar, Select-Chips, Board Column, Tab Bar, Breadcrumb, Bottom Bar, Tree; Zweck der Bibliothek: Views bauen, die später in TL-Views übersetzt werden; Bewegung (Slide, Tile Stack, Halbton-Raster) nur als Standbild; eingeklappter Split zeigt den Knopf unter statt über dem Titel; offen: Image Field ohne ganzseitige Ansicht und Bild-Editor, Rich Text ohne Quelltext-Modus; Flächen folgen der Dichte nicht (`skalen.md` 24.11.), Scrollknöpfe der Tabs); Bibliothek vollständig, offen nur die genannten Abweichungen; Abgleich mit den View-Elementen in `docs/figma-view-abgleich.md` (Stand master 04.12.): für die Übersetzung fehlen vor allem Form-Behälter und Formular-Gruppe, `side-rail` (ersetzt `chat-rail`), Wurzeln als Slot (Table, Accordion, Dashboard, Board), Slots in App Shell, App Bar, Sidebar, Panel-Kopf; Doku-Instanzen am 26.11. alle auf die neueste Fassung umgehängt | Figma `02fje…` / `r0LC…` |
| TSX-Lint: kein Hex, kein `style={{ color }}`, nur `tl-`-Klassen; Restfunde `ColorPopup.tsx` `#000000`, Serverwert im Klassennamen `tl-{stack,columns,grid}--gap-${gap}` | 1 | offen | Spec §5 |

**Offen zu entscheiden** (Hendrik):

* Wo `derive` rechnet — Bauzeit, Browser oder Theme-Editor (Bernhards TL-Script-Einwand 25.09.; Empfehlung
  Theme-Editor; Übergabe `docs/uebergabe/`).
* Icon-Set: entschieden 17.11. — eigenes Set auf Lucide-Basis, gefüllt nur als Zustand (`skalen.md` „Icon-Set“).
  Erhebung in `docs/migration/icon-erhebung.md` (491 Glyphen, Lucide deckt fast alle). Kunden mit eigener
  Bibliothek (z. B. MB) berührt es nur über Theme-Schlüssel und `ThemeIcon`-Quellen. FA/BI verschwinden ganz (20.11.):
  Migration inkl. Modelldaten, danach Ratsche. Das Set ist die Basis für alle Icons, auch
  `tl-icon`-Font und PNG-Icons (20.11.). Schnitt entschieden (Bild-Erhebung in
  `docs/migration/`): tote Dateien vorgemerkt in #30478,
  !2442 geschlossen (23.11., bhu: Quellen der Legacy-Icons): die 210 Dateien sind nur vorgemerkt, Prüfung nach Abschalten der Legacy-Oberfläche (`bild-erhebung.md` §2); Font und Spinner-GIFs fallen. Strichstärke 2 px (20.11.). Offen: 124 unsichere
  Dateien, Startliste.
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
  XML-Werte von `UIThemeService` gegen `tokens.css` gewinnen. Vorlage für das Gespräch mit Bernhard:
  `docs/analyse/2026-12-01-29909-entscheidungsvorlage.md` (eine Frage: Theme zur Laufzeit ändern?).
* **Reviews jhu (01.12.):** !2569 freigegeben; Kommentar ohne Freigabe an !2483 (erst #29909), !2546 (Fenster unter
  die Insel verschiebbar, MUI 16 px, Tests), !2547 (5 s am interaktiven Tooltip), !2548 (Reveal im Klick für iOS,
  Test), !2550 (Chevron-Commit `638fc1e03e` gepusht, Jenkins angefragt). Rücklink in `skalen.md` (01.12.). Nach dem Merge in
  `skalen.md` nachtragen und dabei entscheiden: `env()` ohne Token (!2546), Touch-Regel der Segmente (!2548).
* **Spaltenfilter:** keine neue Gestaltung, bis Bernhard die Semantik entscheidet (U64).
* **Tabelle ohne Schatten** (23.11., `skalen.md`): Ticket #30507 (angenommen, ohne weiteres Review), Engine-Branch `CWS/CWS_30507_table_no_shadow` (`8105e2d003`) lokal, Gates grün; wartet auf Push, PR und Merge.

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
