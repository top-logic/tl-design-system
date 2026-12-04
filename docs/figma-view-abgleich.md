# Abgleich Figma-Bibliothek ↔ View-Elemente

Stand 04.12.2026, tl-engine-7 master `c03eff89f5`. Grundlage: alle View-Elemente mit `@TagName` in
`com.top_logic.layout.view` und den Modulen, die eigene Elemente beitragen (tl-chat, Passkey, Captcha, BPE, Chart,
Flow, TLScript-Editor) — 113 Elemente; dazu die Komponenten der Figma-Bibliothek `02fjeGJYJVtkS13LqMk7G4`.

**Maßstab (Hendrik 04.12.):** Die Komponenten müssen nicht alles darstellen, vor allem keine Daten. Ein Agent baut
aus einem Figma-View echte TL-React-Views; er braucht aus Figma Struktur, Anordnung und Beschriftung, den Rest
entnimmt er der Doku (Abschnitt „Functions“ je Komponente, `contract.md`). Eine Lücke zählt darum nur, wenn sich
ein View ohne sie nicht zusammensetzen lässt; was nur ein Attribut oder Verhalten ist, genügt in der Doku.

Zweck: Ein künftiger Übersetzer soll einen in Figma gebauten View in `*.view.xml` umsetzen. Die Tabelle sagt je
View-Element, welche Figma-Komponente es zeichnet, wie Attribute und Kinder-Container auf Eigenschaften und Slots
fallen, und was fehlt.

Zeichen: ● vollständig abbildbar · ◐ teilweise · ○ fehlt in Figma · — braucht keine Figma-Entsprechung.

## Grundregeln für die Übersetzung

- **Kinder-Container ↔ Slot.** Wo ein Element `children`/`items`/`tabs`/… nimmt, hat die Figma-Komponente einen Slot.
  Der Inhalt des Slots wird der Reihe nach zu Kind-Elementen.
- **Varianten-Eigenschaft ↔ Aufzählungs-Attribut**, wo die Werte übereinstimmen (`Direction=Row` → `direction="row"`).
- **Zustände sind keine Attribute.** Hover, Pressed, Selected, Current, Open, Error, Loading, Collapsed, Display
  „Compact …“ zeigen Laufzeit oder Breite; der Übersetzer überliest sie.
- **„Surface“ von Card und Inset kommt aus der Umgebung** (`useSurface()`): Card in Card ist `nested`, im Dialog
  `overlay`. Kein Attribut; Card `variant` zeichnet `elevated` wie `outlined` (card.contract.md).
- **Maße aus der Zeichnung:** Breiten von Split-Flächen, Spalten, Fenstern ergeben sich aus den Rahmen (`size`,
  `weight`, `width`), nicht aus Eigenschaften.
- **Daten und Verhalten sind nicht in Figma:** `input`, `rows`, `attribute`, Kanäle, Ausdrücke, Befehle mit Aktion.
  Figma liefert Struktur, Beschriftung und Darstellung; der Rest wird nach der Übersetzung ergänzt.

## Layout

| View-Element | Figma | Attribute / Kinder | Stand |
|---|---|---|---|
| `stack` | Stack | `direction` ↔ Direction, `gap` ↔ Gap, `children` ↔ Items | ◐ `align`, `justify`, `wrap`, `max-width` fehlen (heute nur aus der Lage ablesbar) |
| `inset` | Inset | `children` ↔ Content | ● |
| `columns` / `column` | Columns, je Spalte ein Item | `gap` ↔ Gap, `columns` ↔ Columns; `weight` aus der Breite | ◐ kein eigenes Spalten-Element; Layout=Stacked ist Breite (`breakpoint`), kein Attribut |
| `grid` | — | `min-column-width`, `max-columns`, `gap` | ○ |
| `split-panel` / `pane` | Split | `orientation` ↔ Orientation, Start pane / End pane ↔ `panes` | ◐ nur zwei Flächen; `resizable` fehlt; `size`/`min-size` aus der Breite |
| `overlay` / `layer` | Overlay | Base ↔ Ebene `fill`, Overlay Action ↔ zweite Ebene, Position ↔ `position` | ◐ 3 von 10 Positionen, Aktion fest statt Slot |
| `app-shell` | App Shell | Slots Header ↔ `header`, Notices ↔ `notices` (Show notices), Content ↔ `content`, Footer ↔ `footer` | ● (04.12.) |
| `full-page` | — | Kinder | — Wurzel einer Seite, in Figma der Rahmen |
| `side-rail` / `section` | — (nächstliegend Sidebar eingeklappt + Accordion Section) | Leiste mit Icon und Badge je Abschnitt; offen gestapelte Abschnitte mit Kopf; `side` (Seite), `width`, unterhalb `drawer-below` als Drawer | ○ neu auf master (#30568), ersetzt `chat-rail`; trägt die Chat-Seitenleiste und jede einklappbare Spalte neben einer Liste |
| `display-switch` | — (Display=Regular/Compact an den Figma-Komponenten) | `regular` ↔ breiter Entwurf, `compact` ↔ schmaler Entwurf | — Struktur; zwei Entwürfe desselben Views werden zu einem Element |
| `adaptive-detail` | Adaptive Detail | `detail-display` ↔ Display Split/Drawer; Compact-Zustände sind Breite | ● |
| `tile-stack` | Tile Stack | Frame ↔ aktuelle Kachel; `frames` sind Routen | ◐ Routen nicht abbildbar |
| `login-backdrop` | Login Backdrop | `children` ↔ Card; `logo`, `title` fest | ● |

## Behälter

| View-Element | Figma | Attribute / Kinder | Stand |
|---|---|---|---|
| `panel` | Panel | `title` ↔ Titlebar Title, `appearance` ↔ Surface Plain/Card, `children` ↔ Body; freigegebene Titlebar: `title-content` ↔ Content-Slot, Befehle ↔ Actions-Slot | ● (04.12.); Content steht in Figma vor den Aktionen, im Code direkt hinter dem Titel; `command-display`, `hover-actions` nur Doku |
| `card` | Card | `title` ↔ Titlebar, `children` ↔ Body, `header-content` ↔ Content- und Actions-Slot der Titlebar | ● (04.12.); `padding` nur Doku |
| `window` | Dialog | `title` ↔ Titlebar (freigegeben, Content- und Actions-Slot), `children` ↔ Body, `actions` ↔ Footer-Slot (Button Bar) | ● (04.12.); `resizable`, Größe nur Doku |
| `tab-bar` / `tab` | Tab Bar / Tab | `tabs` ↔ Tabs; `label`, `icon` ↔ Label, Glyph | ◐ Inhalt des aktiven Reiters liegt außerhalb der Tab Bar; Badge am Reiter fehlt |
| `accordion` / `section` | Accordion / Accordion Section | `label`, `icon`, `expanded` ↔ Label, Icon, Expanded; `children` ↔ Panel | ◐ Accordion-Wurzel kein Slot; `commands` nur als Boolean Action; `exclusive`, `command-display` fehlen |
| `wizard` / `step` | Wizard (+ Steps) | `counter`/`progress`/`step-list` ↔ Header; `children` ↔ Step content | ◐ Schrittliste (Steps) kein Slot; `icon` am Schritt fehlt |
| `dashboard` / `tile`, `tiles` | Dashboard (Tile = Panel) | Einträge ↔ Kacheln; `label` ↔ Titlebar; `tiles` erzeugt eine Kachel je Objekt einer Liste (neu, #30549) | ◐ Dashboard kein Slot; `width` (quarter…full), `row-span` fehlen; gespeicherte Anordnung ist Laufzeit |
| `object-list` | List / Item | `item` ↔ Item, `empty-text` ↔ Status Empty | ◐ `layout=grid` fehlt |
| `form` / `fields` | Form | `children` ↔ Fields (Form Field, Form Group), `max-columns` ↔ Columns 1/2, `noModelMessage` ↔ Content=Empty | ● (04.12.); `label-position` des Layouts steht je Feld, Bearbeitungsmodus nur Doku |
| `group` (Formular) | Form Group | `label` ↔ Title, `border` ↔ Border None/Separator/Outlined, `collapsible`/`collapsed` ↔ Collapsible/Expanded, Kopfknöpfe ↔ Actions, Kinder ↔ Body | ● (04.12.) |
| `config-form` | Form | | ● wie `form` |
| `popover` | Popover Anchor | `trigger` ↔ Trigger-Slot, `content` ↔ Content-Slot des freigegebenen Popover | ● (04.12.); `placement`, `open-on` nur Doku |
| `menu`, `context-menu` | Menu (Popover mit Menu Item) | Einträge ↔ Inhalt des Popover-Slots; `command-group` ↔ Gruppe von Menu Items | ◐ `page` (Zeile mit gewählter Option, öffnet eine Unterseite) fehlt als Menu Item mit Wert und Pfeil |
| `floating-action` | Floating Action | `actions` ↔ Type Single/Extended/Speed dial, `label` | ◐ `position` fehlt |

## Navigation

| View-Element | Figma | Attribute / Kinder | Stand |
|---|---|---|---|
| `app-bar` | App Bar | `title`, `variant` ↔ Title, Variant; Slots Leading ↔ `leading`, Content ↔ `children`, Actions ↔ Befehle, Trailing ↔ `trailing` (Show … blendet aus) | ● (04.12.) |
| `sidebar` | Sidebar | Slots Header ↔ `header`, Items ↔ `items`, Footer ↔ `footer`; in State=Collapsed ↔ `header-collapsed`, `footer-collapsed`; `collapsed` ↔ State | ● (04.12.) |
| `nav-item`, `command-item` | Sidebar Item | `label`, `icon` ↔ Label, Glyph | ◐ Badge fehlt |
| `group` (Sidebar) | Sidebar Item, Group=true | `label`, `icon`, `expanded`, `items` ↔ Kinder | ◐ Kinder kein Slot |
| `section` (Sidebar) | Menu Header im Items-Slot | `label` | ◐ |
| `bottom-bar` / `item` | Bottom Bar / Bottom Bar Item | `items` ↔ Items, `label`, `icon` | ◐ Badge fehlt |
| `breadcrumb`, `tile-breadcrumb` | Breadcrumb | Ebenen ↔ Levels | ● |
| `scroll-link` | Button, Appearance=Link | `label` | ● |

## Eingaben

`field` und `value-input` zeichnen ein Form Field; das Steuerelement richtet sich nach dem Attributtyp
(`input-control`). Es steht im Slot „Input“ des Form Field (seit 04.12.); die Komponente darin ist der Hinweis auf
den Typ.

| Figma im Form Field | Attributtyp / Steuerelement | Stand |
|---|---|---|
| Field | Text, Zahl, Datum, Passwort | ● |
| Select (Content=Chips bei `multiple`) | Auswahl, Referenz | ● |
| Choice (Checkbox/Switch), Segmented, Chip | Boolean, kleine Auswahl | ● |
| Slider, Swatch, Color Picker, Icon Picker, File, Value List, Rich Text, Image Field | Zahl im Bereich, Farbe, Icon, Binär, Liste, HTML, Bild | ● |
| Compact Field | Feld in der Tabellenzelle | ● |

| Attribut | Figma | Stand |
|---|---|---|
| `label` | Form Field Label | ● |
| `placeholder`, `clearable`, `icon` | Field Placeholder, Clearable, Show icon | ● |
| `label-position` (default, above-value, above-input, before-value, after-value, hide-label, placeholder) | Label position Top/Side/After/Hidden | ◐ 4 von 7, Rest in der Doku |
| `readonly` / Ansichtsmodus | Field Value im Input-Slot | ● (04.12.) |
| `full-line` | Form Group über beide Spalten | ◐ |

## Anzeige

| View-Element | Figma | Attribute | Stand |
|---|---|---|---|
| `text` | Text | `tone` ↔ Tone (primary = Default, on-color = On brand), `overflow` ↔ Truncate | ◐ `variant` (10 Typo-Klassen) keine Eigenschaft, nur Textstil; `appearance=pill` → Pill |
| `divider` | Divider | `orientation`, `label-position`, `inset` ↔ Type | ● |
| `avatar` | Avatar | `size` ↔ Size | ◐ Badge fehlt |
| `image` | Media | `fit` ↔ Fit | ● |
| `pdf`, `html` | Media (Document/Preview), Prose | `display` | ◐ |
| `theme-icon` | Icon-Instanz | `size` | ◐ keine Größen |
| `progress` | Progress | `label`; mit/ohne `fraction` ↔ Determinate/Indeterminate | ● |
| `relative-time` | Text | | ● |
| `alert` | Alert | `severity` ↔ Role, `title`, `message`, `closable`, `commands` ↔ Actions | ● |
| `maintenance-notice`, `session-timeout-notice` | Alert, Type=Notice Bar | | ● |
| `job-status` | Job Status | `closable` | ● |
| `table` | Table aus Header Cell, Row, Cell | Spalten ↔ Header Cells (`label`, sortierbar, Filter), `group-by` ↔ Row Group, Zahl ↔ Cell Content Number | ◐ Table kein Slot; Auswahl-Kästchen, Filterleiste, Bearbeiten in der Zelle, fixierte Spalten fehlen |
| `tree-table` | — | | ○ |
| `composition-table` | Table | | ◐ wie `table` |
| `tree` | Tree / Tree Node | Knoten ↔ Nodes | ● |
| `data-list` / `line` | List / List Item | `lines` ↔ Primary/Secondary, `leading`/`trailing` ↔ Leading/Trailing, `empty-text` ↔ Status | ◐ Kopf mit `title` und `search`, `group-by`, `row-actions` fehlen |
| `kanban-board` → `data-grid` | Board / Board Column / Board Card | Spalten ↔ Board Column (Cards-Slot, Titel mit Anzahl), `card` ↔ Board Card | ◐ Board kein Slot. **Offen in !2622 (#30666):** `data-grid` löst `kanban-board` ab, mit optionalen Zeilen (Swimlanes, `rows`, `row-label`, Anzahl je Zeile) und `hide-empty-columns`/`-rows`; das Paket benennt `board` in `data-grid` um. Nach dem Merge: Figma Board → Data Grid umbenennen, Variante mit Zeilenköpfen dazu |
| `calendar` | Calendar Month | `granularity` MONTH | ◐ DAY, WEEK, WORK_WEEK, YEAR fehlen |
| `chart` | Chart | Bar/Line, `noDataMessage` ↔ Empty | ● |

## Ohne Figma-Entsprechung

**Struktur ohne eigene Darstellung** — braucht eine Konvention im Figma-Entwurf (offene Entscheidung, s. u.):
`view`, `view-ref`, `dynamic-view`, `switch`/`case`, `visible-if`, `anchor`, `slot`, `slot-content`,
`if-passkey-usage`.

**Fachliche Spezial-Elemente**, nicht im Design System gebaut: `bpmn-editor`, `flow-diagram`, `tlscript-editor`,
`config-editor`, `design-tree`, `audio-player`, `audio-recorder`, `photo-capture`, `download`,
`login-methods`, `login-commands`, `second-factor-choice`, `passkey-login`, `passkey-registration`, `captcha`
(Login Form zeigt Anmeldeweg und Alternativen nur als Bild).

**Chat (tl-chat)** — `chat`, `chat-dock`, `chat-conversation`, `chat-sources`, `presentation-pane` (zeigt, was auf
einem Kanal steht, als Formular, Tabelle oder Diagramm, mit Zurück): ○ ganze Oberfläche fehlt in der Bibliothek.
Die Seitenleiste der Chat-Views ist seit #30568 das allgemeine `side-rail` (Layout). `chat-channels`,
`page-selection` sind Daten.

## Figma ohne eigenes View-Element

Toolbar und Button Bar (Befehle von Panel, App Bar, Window), Badge (`badge` an Item, Reiter, Avatar), Tooltip,
Status, Skeleton, Spinner (Laufzeit), Drawer (Adaptive Detail, Sidebar mobil), Steps (Wizard), Titlebar (Panel,
Card, Window), Reorder List (Spaltenwahl), Drop Target, Drop Hint, Slide (Bewegung). Sie sind Teile oder Zustände
anderer Elemente; der Übersetzer erzeugt aus ihnen kein eigenes Element.

## Was für die Übersetzung fehlt — nach Gewicht

1. ~~Form-Behälter und Formular-Gruppe~~ — gebaut 04.12.: Form, Form Group, Form Field mit Input-Slot und Lesewert
   (Field Value).
2. **Wurzeln als Slot**: Table (Spalten), Accordion, Dashboard, Board, Wizard-Schritte, Steps. Heute feste Anzahl,
   in einem View beliebig viele.
3. ~~Fehlende Slots in Bestehendem~~ — gebaut 04.12.: App Shell, App Bar, Sidebar, Titlebar (Panel, Card, Dialog,
   Drawer), Dialog-Fuß, Popover Anchor.
4. **Fehlende Eigenschaften**: Stack `align`/`justify`/`wrap`, Card `padding`, Text `variant`, Dashboard-Kachel
   `width`/`row-span`, Badge an Tab, Sidebar Item, Bottom Bar Item, Avatar.
5. **Fehlende Elemente**: `side-rail` (neu, in jedem Chat-View), `grid`, `tree-table`, Kalender Tag/Woche,
   Chat-Oberfläche; im Menü die Zeile `page`.

## Offene Entscheidungen

- **Struktur-Elemente ohne Darstellung** (`switch`, `visible-if`, `view-ref`, `slot`): Wie markiert ein Entwurf sie?
  Vorschlag: Rahmen mit Namensschema `view-ref: <pfad>` / `visible-if`, die der Übersetzer liest und Figma nur als
  Gruppierung zeigt.
- **Daten und Befehle**: entschieden (04.12.) — nicht im Entwurf; der Agent ergänzt sie nach der Doku.
- **Namen angleichen**: Figma-Namen weichen vom Tag ab (Split ↔ `split-panel`, Dialog ↔ `window`, List ↔
  `data-list`, Board ↔ `data-grid` (nach !2622), Media ↔ `image`). Umbenennen oder Zuordnung im Übersetzer?
