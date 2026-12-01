# #29909 Kundenthemes: Vorlage für die Entscheidung mit Bernhard

**Stand:** 2026-12-01 · Anlass: Review !2483 (jhu, #30521) · Grundlage: `2026-10-19-kundentheme-lebenszyklus.md`
(Optionen im Detail), Trac #29909 (offen seit 19.10., Owner hpe, CC bhu). Das Ergebnis kommt nach `docs/skalen.md`,
Abschnitt „Themes: eine dritte Achse“.

## Warum jetzt

!2483 zeigt, dass der Bedarf echt ist: Eine Anwendung will je Theme Rollen des Design Systems setzen (sein Beispiel:
größere Schrift im Theme „Glas“). Weil #29909 offen ist, gibt es dafür nur einen wirksamen Weg, die XML-Konfiguration
von `UIThemeService`, und !2483 lässt diese gegen `tokens.css` gewinnen. Damit wächst genau der Weg, der laut
`skalen.md` wegfällt, und er umgeht die Kontrastprüfung: Ein Theme setzt `surface-brand` auf Gelb, `text-on-brand`
bleibt weiß, und kein Gate meldet etwas. Kommentar an !2483 vom 01.12.: erst fragen, was die Anwendung braucht, und
lieber #29909 entscheiden.

## Stand am 01.12. (im Code nachgesehen)

| | heute |
|---|---|
| `UIThemeService` | liest Themes aus `tl-react-theme.config.xml` (`default`, `dark`, `extends`), speichert die Wahl je Person (`react.theme`), folgt sonst dem Betriebssystem, setzt `data-theme`, `data-theme-mode`, `data-tl-mode` |
| Werte in der XML | noch die alten Rollen (`background`, `border-subtle`, `body-02-font-size` …). **Nicht tot**: auf React-Seiten lesen sie noch fünf Stellen, und `theme-tokens.md` beschreibt sie als Schnittstelle (siehe „Leser der XML-Werte“) |
| `data-tl-theme` | Der Client reagiert darauf (`token-px.ts`, Diagramme), der Server setzt es nicht |
| `derive` | Node-Kommando zur Bauzeit, schreibt `<theme>.theme.css` unter `[data-tl-theme]`; kein Schritt in einem Anwendungsbuild |

## Leser der XML-Werte (Suche am 01.12., Engine `origin/master` 9dad0aa42a)

`UIThemeService` schreibt jeden XML-Wert als `--<name>` ohne Präfix. Gesucht: `var(--<name>)` und `'--<name>'` für alle
95 Namen der XML, in allen Dateien außer den Konfigurationen. 1503 Treffer; die meisten gehören nicht hierher.

**Leser auf React-Seiten** (dort steht nur der Block von `UIThemeService`):

| Stelle | liest | ohne Wert |
|---|---|---|
| `tl-chat/ui/src/styles.css` (Chat, auch im Klassik-Host über `tl-chat-classic`) | 41 Namen, davon 12 ohne Fallback: `text-secondary` 83-mal, `border-subtle` 51, `button-primary` 42, `text-primary` 40, `layer`, `layer-hover`, `layer-01` … | Farben fallen aus; die 29 Fallbacks enden in Hex-Werten, nicht in Rollen |
| `tl-ai-demo/…/tl-ai-demo-shell.css` | 7 Namen ohne Fallback (`layer-01`, `text-primary`, `border-subtle` …) | Kopfzeile ohne Farben |
| `layout.react/…/tlReactBase.css` | `background-image` | kein Hintergrundbild (Theme „glass“) |
| `layout.react.wysiwyg/…/TLWysiwygEditor.css` | `corner-radius` | eckige Ecken |
| `demo.react/…/tl-demo-react.css` | `shadow-glow`, `surface-blur` (Demo-Theme „glass“) | kein Glas-Effekt |
| `layout.view/…/tl-docs/view-layer/theme-tokens.md` | dokumentiert `corner-radius`, `surface-blur`, `background-image` als Theme-Token | Doku beschreibt einen Weg, der wegfällt |

**Schreiber unter denselben Namen:** `layout.react.mui/react-src/themeProperties.ts` schreibt die alten Namen
(`--text-primary`, `--body-02-font-size` …) aus dem MUI-Theme, damit die genannten Leser auch unter MUI Werte haben.
Fällt die XML, bleibt der MUI-Adapter der einzige Lieferant dieser Namen.

**Keine Leser von `UIThemeService`:** die klassische Oberfläche (`themes.core/*.css`, JSPs unter `administration/`,
`*.layout.xml`, `tl-ai-classic`, `graphic.blocks.server`, `codeedit`, `model.search`, `monitoring`). Das klassische
Theme definiert dieselben Namen selbst (`themes.core/…/theme-settings.xml`, z. B. `text-primary`, `spacing-03`,
`corner-radius`) auf `:root` der klassischen Seite. Im Klassik-Host schreibt `tl-react-host.js` den Block von
`UIThemeService` auf den Host um (`:scope`), nicht auf `:root`. Aus dem Code geschlossen, nicht im Browser geprüft.

**Folge:** „XML-Werte entfallen“ ist keine Löschung, sondern eine Migration: Chat, AI-Demo-Kopf, Wysiwyg und
`tlReactBase.css` auf `--tl-*`-Rollen, `theme-tokens.md` neu. Und drei Werte haben im Paket heute keine Rolle und keinen
Eintrag in der Basisdatei: `background-image`, `surface-blur`, `shadow-glow` (alle aus dem Demo-Theme „glass“). Die
Basisdatei kennt heute `color`, `font` und `measure`.

## Antwort von jhu an !2483

Bis 01.12. keine Antwort auf den Kommentar vom 01.12. Stand des PR: offen, Jenkins grün (Build 1904), die Punkte aus
Review 44942 hat jhu am 26.11. umgesetzt (Klassik-Host über `:where(:scope)`, Standard-Theme über
`:root:not([data-theme])`). Die Ticket-Texte von #30521 liegen laut jhu bei der Produktverantwortung. Sein
Browser-Beleg nennt das Ziel: ein Theme „Glas“ mit `tl-font-size-body` 1.125rem, ein „Glas dunkel“ mit
`tl-text-primary` — also eine Schriftrolle **und** eine Farbrolle.

## Die eine Frage, an der alles hängt

**Muss ein Admin ein Theme in der laufenden Anwendung ändern können, ohne Neubau?**

- **Nein** → Weg A genügt: Die Basisdatei `<theme>.primitives.json` liegt im Anwendungsmodul, der Maven-Build rechnet
  sie mit dem `derive` der Paketversion und hängt das Ergebnis über `ClientResources` ein. Ein TopLogic-Update baut
  ohnehin neu, also kann ein Theme nicht veralten.
- **Ja** → Weg C dazu: Ein Theme-Editor rechnet im Browser des Admins mit demselben Kern und speichert Ergebnis und
  Fingerabdruck; nach einem Update rechnet der Client beim Laden selbst (B), bis neu gespeichert ist.

Verworfen bleibt: Rechnen auf dem Server (Java-Port des Kerns = zweite Wahrheit, oder GraalJS nur für Themes).

## Empfehlung

1. **Weg A jetzt**, mit Fingerabdruck der Rollen- und Paarliste im Kopf von `tokens.css` und jeder Theme-Datei.
   Abweichung = veraltet: Test im Anwendungsmodul, Warnung beim Start.
2. **`UIThemeService` wird zum Wähler.** Er setzt `data-tl-theme` statt `data-theme`, listet die gerechneten Themes
   und behält Nutzerwahl, Systemfolge und Vererbung (die Vererbung löst die Kaskade: Was ein Theme nicht setzt, bleibt
   beim Wert von `:root`). Die XML-Werte entfallen, nachdem ihre Leser auf `--tl-*` umgestellt sind.
3. **C erst, wenn Frage 1 mit Ja beantwortet ist.** Der Fingerabdruck aus Punkt 1 trägt C später mit.
4. **!2483 nur als befristete Brücke**, falls eine Anwendung vor Punkt 2 etwas braucht: Schrift- und Maßrollen,
   keine Farbrollen, mit Verweis auf #29909.

## Fragen an Bernhard

| # | Frage | Folge |
|---|---|---|
| 1 | Laufzeit-Änderung nötig? Wer ändert: der Admin beim Kunden oder nur das Projektteam? | nein → A; ja → A + C |
| 2 | „TL-Script ist dynamisch“ (25.09.): Themes zur Laufzeit, oder TL-Script als Lieferant der Grundwerte? | Grundwerte je Objekt oder Nutzer sind kein Theme, sondern die Wahl einer Rolle (`data-tl-role`) |
| 3 | Wo liegt die Basisdatei: als Konfiguration im Anwendungsmodul oder in der Datenbank? | folgt aus 1 |
| 4 | Einverstanden: `UIThemeService` setzt `data-tl-theme`, XML-Werte entfallen? | Weg für !2483 und jede Anwendung mit eigenem Theme |
| 5 | Was braucht die Anwendung hinter !2483 konkret? jhus Beleg setzt Schrift und `text-primary` | entscheidet, ob die Brücke nötig ist und ob sie Farbrollen ausschließen kann |
| 6 | Effekte im Theme: Glas braucht `background-image`, `surface-blur`, `shadow-glow`. Gehören sie in die Basisdatei (neue Rollen im Paket) oder bleiben sie Sache der Anwendung (eigenes Stylesheet unter `[data-tl-theme]`)? | ohne Antwort kann `derive` das Demo-Theme „glass“ nicht ersetzen |

## Reihenfolge danach

1. Entscheidung in `skalen.md`, `STATUS.md`; Folie 8 der Präsentation v2 nur, wenn sich das Versprechen ändert.
2. Fingerabdruck in `generate` und `derive`, mit Test.
3. Maven-Schritt für `derive` im Anwendungsbuild, Beispiel im Demo-Modul.
4. Leser der XML-Werte auf `--tl-*` umstellen (Chat, AI-Demo-Kopf, Wysiwyg, `tlReactBase.css`, `theme-tokens.md`),
   dann `UIThemeService` auf `data-tl-theme` und gerechnete Themes, XML-Werte streichen (RequiresMigration).
5. Bei Ja zu Frage 1: Theme-Editor (C) mit Rückfall B.
