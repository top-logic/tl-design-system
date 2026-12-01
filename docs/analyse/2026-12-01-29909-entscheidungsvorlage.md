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
| Werte in der XML | noch die alten Rollen (`background`, `border-subtle`, `body-02-font-size` …). In CSS und TS der Engine liest sie niemand mehr: **tote Ausgabe** |
| `data-tl-theme` | Der Client reagiert darauf (`token-px.ts`, Diagramme), der Server setzt es nicht |
| `derive` | Node-Kommando zur Bauzeit, schreibt `<theme>.theme.css` unter `[data-tl-theme]`; kein Schritt in einem Anwendungsbuild |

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
   beim Wert von `:root`). Die XML-Werte entfallen; sie werden heute schon nicht mehr gelesen.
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
| 5 | Was braucht die Anwendung hinter !2483 konkret? | entscheidet, ob die Brücke nötig ist |

## Reihenfolge danach

1. Entscheidung in `skalen.md`, `STATUS.md`; Folie 8 der Präsentation v2 nur, wenn sich das Versprechen ändert.
2. Fingerabdruck in `generate` und `derive`, mit Test.
3. Maven-Schritt für `derive` im Anwendungsbuild, Beispiel im Demo-Modul.
4. `UIThemeService` auf `data-tl-theme` und gerechnete Themes, XML-Werte streichen (RequiresMigration).
5. Bei Ja zu Frage 1: Theme-Editor (C) mit Rückfall B.
