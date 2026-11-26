# Welche Icons kommen in React an? Zählung für den Umstieg auf das eigene Icon-Set

Stand: `origin/master` von tl-engine-7, Commit `79a25dd5317fa5998fb0c3652e0e996d71c287bd` (26.11.2026). Nur gelesen (`git grep`, `git show`), nichts ausgecheckt. Die Zählung belegt, sie entscheidet nichts. Grundlage ist der Weg in `docs/skalen.md` („Icon-Set: ein eigenes, auf Lucide-Basis“, „Der Weg“): Geltungsbereich ist React, was nur Classic zeichnet, wird nicht migriert, Modelldaten zählen mit.

Die Fundstellen stehen einzeln in `react-icon-zaehlung.tsv` (1670 Zeilen). Spalten: `alt` (der Wert, wie er im Quelltext steht), `herkunft` (FA, BI, tl-icon, Bild, sonstiges), `kategorie` (A bis G, unklar), `fundstelle` (Pfad:Zeile), `modul`, `demo`, `auch_classic` (ja/nein/unbekannt), `lucide` (aus `icon-erhebung.md` bzw. `bild-erhebung-dateien.tsv`, `bild-erhebung.md` Abschnitt 6a für `tl-icon`, sonst leer). Zusätzlich hinten: `glyph` (der aufgelöste Wert, bei `theme:KEY` der Wert hinter dem Schlüssel), `schluessel` (Theme-Schlüssel, falls vorhanden), `bemerkung`. Bei `cssIcon("bi bi-x")` steht in `alt` der Wert mit ergänztem `css:`.

## Kopfzahlen

**Fundstelle** ist eine TSV-Zeile, **verschiedener alter Wert** ein verschiedenes Paar (`herkunft`, `glyph`), also ein aufgelöster Glyph oder Bildpfad. `fa-solid fa-play` und `fas fa-play` sind derselbe Wert, `fa-star` und `bi-star` zwei. Die Herkunftsspalten zeigen Fundstellen / verschiedene Werte.

| Kategorie | Fundstellen | davon Demo | verschiedene Werte | FA | BI | tl-icon | Bild | sonstiges |
|---|---:|---:|---:|---|---|---|---|---|
| A React-Client-Konstanten | 77 | 0 | 59 | 74 / 56 | 3 / 3 | – | – | – |
| B React-Views (`*.view.xml`) | 624 | 312 | 190 | 10 / 7 | 613 / 182 | – | – | 1 / 1 |
| C Theme-Schlüssel, Java-Literale | 190 | 11 | 156 | 74 / 55 | 94 / 80 | 1 / 1 | 21 / 20 | – |
| D Modelldaten | 110 | 49 | 80 | 57 / 37 | 14 / 14 | 2 / 2 | 32 / 27 | 5 / 0 |
| G Konfiguration React-Elemente | 11 | 2 | 10 | – | 11 / 10 | – | – | – |
| **A bis D und G zusammen** | **1012** | **374** | **379** | **215 / 113** | **735 / 235** | **3 / 2** | **53 / 28** | **6 / 1** |
| E Angebot der Icon-Auswahl (Bibliotheken) | 3 | 0 | 3 | 1 / 1 | 1 / 1 | 1 / 1 | – | – |
| F Paket-Specimen (`*.spec.html`) | 362 | 0 | 76 | – | 362 / 76 | – | – | – |
| unklar | 293 | 12 | 245 | 98 / 82 | 4 / 4 | 26 / 17 | 165 / 142 | – |

* **Sicher in React: 1012 Fundstellen, 379 verschiedene Werte** (113 FA, 235 BI, 2 `tl-icon`, 28 Bildpfade, 1 sonstiger). 283 davon kommen auch außerhalb der Demo-Module vor, **96 nur in Demo-Modulen** (12 FA, 69 BI, 14 Bild, 1 sonstiger). In Schreibweisen gezählt (`css:fa-solid fa-play` ≠ `css:fas fa-play`) sind es 394.
* Die Zeilen in B und D mit `theme:KEY` sind Verweise, keine Werte. Sie tragen den aufgelösten Wert in `glyph`, zählen aber als eigene Fundstelle, weil dort ein Name steht, der migriert wird.
* **E** sind drei Bibliotheken, die die Icon-Auswahl anbietet, nicht Verwendungen. Angebot: Font Awesome 1895 Namen, davon 2060 wählbare Glyphen (solid 1402, brands 495, regular 163); Bootstrap Icons 2050; `tl-icon` 256. Zusammen 4366 wählbare Glyphen. Beide Auswahlen (`ReactIconSelectControl.loadIconBundles` und `IconInputControl.parseResources`) lesen dieselbe Konfiguration `IconInputControl$Config`; deshalb ist `auch_classic` hier `ja`.
* **F** sind nur Bootstrap Icons (`bi bi-…`), keine Font-Awesome- und keine `tl-icon`-Font-Klassen. `tl-icon` ist dort die Größenklasse des Pakets. Außerhalb von `src/` stehen weitere 11 Treffer in `tl-design-system/specimen`, in den `*.contract.md` 15 (beide nicht gezählt).
* **`auch_classic`**: C: 66 `ja`, 45 `nein`, 79 `unbekannt` (alle `@TypeIcon`; zwei weitere der 81 stehen in Dateien mit Classic-Merkmal und sind `ja`, siehe Grenzen); D: 110 `ja`, per Definition; A und G `nein`; B 616 `nein`, 8 `ja` (Schlüssel, die auch Classic liest).

### Vergleich mit den Erhebungen 1 und 2

Erhebung 1 (`icon-erhebung.md`, Stand `d4d9867579`) nennt 491 Glyphen und 1416 Fundstellen. Dieselbe Zählweise (jedes `fa-…`/`bi-…`-Token außerhalb von Bibliotheksmodulen, Tests, Doku, Specimen, Migrationswerkzeug) auf `79a25dd531` ergibt 1503 Fundstellen und 509 Glyphen (262 FA, 247 BI). Der Zuwachs kommt von den neuen Commits. Zerlegt nach Leser:

| Gruppe (Token-Fundstellen FA + BI) | Fundstellen | verschiedene Glyphen (FA / BI) |
|---|---:|---|
| alle (Erhebung 1, nachgezählt) | 1503 | 509 (262 / 247) |
| in React, sicher (A bis D, G) | 903 | 348 (113 / 235) |
| unklar (Leser nicht eindeutig) | 94 | 83 (79 / 4) |
| nur Classic (Themes ohne React-Leser, Layouts, JSP, Java, JS, CSS) | 406 | 191 (177 / 14) |
| Kommentar, Doku (Javadoc, `.properties`, XML-Kommentar, `.proto`) | 100 | 24 (11 / 13) |

Die Glyphzahlen der Gruppen überlappen, ihre Summe ist größer als 509. Von den 1503 Fundstellen fallen **406 als Classic-only weg** (27 %), 100 sind Kommentar. Beim Font Awesome fällt der größere Teil weg (386 von 700 Fundstellen), bei den Bootstrap Icons fast nichts (20 von 803), weil BI fast nur in den React-Views steht. Die 406 Classic-Fundstellen verteilen sich auf: Theme-Settings 207, Layouts/JSP 154, Java (`Icons`-Defaults von Classic-Schlüsseln) 14, JS 13, HTML 9, CSS 8, XML 1.

* **`tl-icon`** (Erhebung 2: 252 Glyphen im Font, 32 im Repo benutzt): `css|colored:tl-icon …` kommt 46-mal vor, 32 verschiedene Glyphen. In React sicher 2 Fundstellen / 2 Glyphen (`chain` über `mime.TLEnumeration`, `cross` im Changelog-Modell), unklar 26 / 17, nur Classic 18 / 17.
* **Bilddateien** (Erhebung 2: 1175 Dateien, davon 274 gelesen, 124 unsicher, 266 tot): Als Icon-Wert stehen 229 Bild-Definitionen (226 Theme-Einträge, 3 `@DefaultValue`) mit 202 verschiedenen Pfaden. In React sicher: 21 Definitionen, mit den Modelldaten und Verweisen 28 verschiedene Pfade, in Erhebung 2 24 `gelesen`, 4 `unsicher`. Unklar: 164 Definitionen / 141 Pfade (Erhebung 2: 48 gelesen, 75 unsicher, 12 tot, 6 nur Test, 1 nicht enthalten), nur Classic: 44 / 42. Der Abgleich Pfad zu Datei geht über den Pfad-Suffix und ist bei gleichnamigen Dateien in mehreren Modulen nicht eindeutig.

## Methode

Alle Zahlen kommen aus `origin/master` `79a25dd531`. `R` ist der Worktree, `T` die TSV. Die ersten Zählungen laufen ohne Skript:

```sh
R=/Users/hendrik/Claude/TopLogic-v8-DesignSystem/_Working-Tree/tl8-wt-30478
T=/Users/hendrik/Claude/TopLogic-v8-DesignSystem/_Working-Tree/doku-30478/docs/migration/react-icon-zaehlung.tsv
git -C $R fetch origin master && git -C $R rev-parse --short=10 origin/master          # 79a25dd531

# A  React-Client: 76 in react-src (ohne Kommentarzeilen), 1 Klassen-Literal in tl-chat/ui
git -C $R grep -n -E "(['\"\`])(css|colored):[^'\"\`]+['\"\`]" origin/master -- '*react-src*/*.ts' '*react-src*/*.tsx' ':!*.test.*' ':!*test-support*' \
  | grep -vE ':[0-9]+:[[:space:]]*(\*|//|/\*)' | wc -l                                     # 76 (davon icons.ts 61)
git -C $R grep -n -E 'bi bi-[a-z]' origin/master -- 'tl-chat/ui/src/*.tsx' ':!*.test.*' | wc -l    # 1 (subagent-card.tsx:455)

# B  React-Views: 616 css/colored-Werte (2 stehen in XML-Kommentaren, albert.view.xml:7,44, nicht gezählt = 614) + 10 theme:KEY
git -C $R grep -h -o -E '(css|colored): ?[A-Za-z0-9_ -]+' origin/master -- '*.view.xml' ':!*/src/test/*' | wc -l
git -C $R grep -h -o -E 'theme:[A-Za-z_][A-Za-z0-9_.-]*' origin/master -- '*.view.xml' ':!*/src/test/*' | wc -l

# D  Modelldaten: 35 css/colored + 67 theme:KEY + Bildpfade (13 Treffer, 5 in XML-Kommentaren, DemoTypes.model.xml = 8)
PS=(-- '*.model.xml' '*/WEB-INF/model/*.xml' '*.bpml.xml' '*.bpmn.xml' '*/WEB-INF/workflow/*.xml' ':!*/src/test/*' ':!*kbase/migration*' ':!test.*' ':!test-*')
git -C $R grep -h -o -E '(css|colored): ?[A-Za-z0-9_ -]+' origin/master "${PS[@]}" | wc -l
git -C $R grep -h -o -E 'theme:[A-Za-z_][A-Za-z0-9_.-]*' origin/master "${PS[@]}" | wc -l
git -C $R grep -h -o -E 'icon="/?[A-Za-z0-9_./-]+\.(png|svg|gif|jpe?g)"' origin/master "${PS[@]}" | wc -l

# G  Konfiguration (conf/autoconf) der React-Module: 12 Treffer, 1 in einem Kommentar (tl-ai-views.conf.config.xml:68) = 11
git -C $R grep -h -o -E '(css|colored): ?[A-Za-z0-9_ -]+' origin/master -- '*/WEB-INF/conf/*.xml' '*/WEB-INF/autoconf/*.xml' ':!*/src/test/*' ':!ext.*' ':!tl-design-system' ':!com.top_logic.layout.icons' | wc -l

# C  Quellen der Schlüssel und Literale (die Zuordnung zu React steht unten)
git -C $R grep -h -E '@TypeIcon\("(css|colored):' origin/master -- '*.java' ':!*/src/test/*' | wc -l          # 81, alle in React-Modulen
git -C $R grep -h -E '@DefaultValue\("(css:|colored:|/)' origin/master -- '*.java' ':!*/src/test/*' | wc -l    # 60 (57 ThemeImage, 3 ThemeVar)
git -C $R grep -h -E '<icon ' origin/master -- '*/WEB-INF/themes/*/theme-settings.xml' '*/WEB-INF/themes/*/theme.xml' | wc -l   # 919 Theme-Definitionen
git -C $R grep -h -E 'ThemeImage\.icon\("(css|colored):|cssIcon\("|@FormattedDefault\("(css|colored):' origin/master -- '*.java' ':!*/src/test/*' | wc -l   # 12

# E  Angebot der Icon-Auswahl (Namen, wählbare Glyphen je JSON; Konfiguration in ext-faConf, ext-bootstrap-icons, tl-layout-icons)
for f in ext.com.fontawesome/src/main/webapp/style/fontawesome/metadata/icons.json ext.com.bootstrap.icons/src/main/webapp/style/bootstrapIconIndex.json com.top_logic.layout.icons/src/main/webapp/webfonts/tl_iconFontMetadata.json; do
  git -C $R show origin/master:$f | python3 -c 'import json,sys; d=json.load(sys.stdin); print(len(d), sum(len(v["styles"]) for v in d.values()))'; done   # 1895 2060 / 2050 2050 / 256 256

# F  Specimen
git -C $R grep -h -o -E '(^|[^A-Za-z0-9_-])(fa|bi)-[a-z0-9-]+' origin/master -- 'tl-design-system/src/*.spec.html' | wc -l      # 362

# Erhebung-1-Zählweise (Vergleich): 1503 Fundstellen, 509 Glyphen
git -C $R grep -h -I -o -E '(^|[^a-zA-Z0-9_-])(fa-[a-z0-9-]+|bi-[a-z0-9-]+)' origin/master -- . ':!*.min.js' ':!*.min.css' ':!*.svg' ':!*package-lock.json' \
  ':!ext.com.fontawesome' ':!ext.com.bootstrap.icons' ':!tl-design-system' ':!*IconReplacer*' ':!*/src/test/*' ':!*.test.*' ':!*/test/*' ':!*test-support*' \
  ':!*.md' ':!*.txt' ':!*/webapp/doc/*' | grep -vE '(^|[^a-z])fa-(solid|regular|brands|font-awesome|brands-400|regular-400|solid-900)$' \
  | sed -E 's/^[^a-z]+//' | tee >(sort -u | wc -l >&2) | wc -l                                              # 509 (stderr), 1503

# tl-icon und Bild als Icon-Wert
git -C $R grep -h -o -E '(css|colored): ?tl-icon +[a-z0-9-]+' origin/master -- . ':!*.md' ':!*.txt' ':!*/src/test/*' ':!ext.*' ':!tl-design-system' ':!*IconReplacer*' ':!*/webapp/doc/*' | wc -l   # 46 (32 verschieden mit sort -u)
git -C $R grep -h -A2 -E '<icon name=' origin/master -- '*/WEB-INF/themes/*/theme-settings.xml' '*/WEB-INF/themes/*/theme.xml' | grep -oE 'value="/[^"]+\.(png|svg|gif|jpe?g)"' | wc -l           # 226 (+3 @DefaultValue = 229)

# Die TSV nachzählen
awk -F'\t' 'NR>1{print $3}' $T | sort | uniq -c                                                # Fundstellen je Kategorie
awk -F'\t' 'NR>1 && $3 ~ /^[ABCDG]$/ && $9!="" {print $2"\t"$9}' $T | sort -u | wc -l          # 379 verschiedene Werte
awk -F'\t' 'NR>1 && $3 ~ /^[ABCDG]$/ && $6=="nein" && $9!="" {print $2"\t"$9}' $T | sort -u | wc -l   # 283 außerhalb Demo
awk -F'\t' 'NR>1 && $3 ~ /^[ABCDG]$/ && $1 !~ /^theme:/ {print $2"\t"$1}' $T | sort -u | wc -l  # 394 Schreibweisen
```

Die Zeilen in C und `unklar` entstehen aus einer Zuordnung Schlüssel → Leser, die kein einzelner Befehl ersetzt. Das Skript liegt nicht im Repo, die Regeln stehen hier, und jede Zeile trägt `schluessel` und `bemerkung`, sodass sich ein Schlüssel von Hand prüfen lässt (`git -C $R grep -n -w '<SCHLÜSSEL>' origin/master`).

1. **Schlüssel.** 1041 Schlüssel: alle `ThemeImage`/`ThemeVar`-Felder der 94 `Icons`-Klassen (`extends IconsBase`, Schlüssel = Klassenname mit Paket + `.` + Feld, 567 Felder) und alle `<icon name="…">` der Theme-Dateien (`theme-settings.xml`, `theme.xml`, 919 Definitionen unter 864 Namen). Werte: `@DefaultValue` und die `value`-Attribute (`expr="%ANDERER%"` ist ein Verweis, keine Zeile).
2. **Lesestellen.** `Icons.FELD` in Java (Klasse über Import oder Paket aufgelöst, oder voll qualifiziert), `theme:KEY` und `%KEY%` in jeder Textdatei, der Schlüssel als String-Literal. Nicht gezählt: Tests, Bibliotheksmodule, Specimen, Doku.
3. **Leser je Datei.** React: `*.view.xml`, TS/TSX, Java mit Import von `com.top_logic.layout.react.` oder `com.top_logic.layout.view.`, mit `ReactImages`/`ReactContext`, oder in einem React-Modul (`com.top_logic.layout.react*`, `com.top_logic.layout.view*`, `tl-chat`, `tl-ai-views`, `tl-security-passkey`, `tl-security-captcha-view`, `com.top_logic.bpe.view`, `com.top_logic.react.flow.server`, `com.top_logic.demo.react*`, `com.top_logic.model.search.react`). Classic: `*.jsp`, `WEB-INF/layouts/**`, `*.layout.xml`, CSS, JS, HTML, Java mit `TagWriter`, `DisplayContext`, `LayoutComponent`, `HTMLFragment`, `FormComponent`, `AbstractControlBase`. Beides trifft zu: Datei zählt für beide. Alles andere (Java ohne dieses Merkmal, `*.config.xml` außerhalb React-Modulen) ist „generisch“. Modelldateien (`WEB-INF/model`, `*.model.xml`, Workflow) zählen als Leser beider.
4. **Verteilung.** Ein Schlüssel mit mindestens einer React-Lesestelle kommt nach C, samt seiner Werte (Default und Theme-Überschreibung, je eine Zeile). Der Schlüssel reicht seine Lesart an die Schlüssel weiter, auf die er per `%…%` verweist. Nur Classic-Lesestellen: nur Classic, keine Zeile. Nur generische oder keine Lesestelle: `unklar`.
5. **Java-Literale** (`@TypeIcon`, `@FormattedDefault`, `ThemeImage.icon("css:…")`, `cssIcon("…")`, `coloredCssIcon`) ohne Kommentarzeilen: React-Datei nach C, generische Datei nach `unklar`, Classic-Datei nur Classic.

Die Summen sind per Skript gegen die Befehle geprüft: A 76 + 1, B 614 + 10, D 35 + 67 + 8, G 11, E 3, F 362; jede dieser Zahlen ist die Anzahl der TSV-Zeilen der Kategorie. In C stimmen die Literale (81 `@TypeIcon`, 4 `ThemeImage.icon`, 2 `@FormattedDefault`) und die Definitionen (36 Defaults, 67 Theme-Werte) mit den Befehlen und den Regeln oben überein, 81 + 4 + 2 + 36 + 67 = 190.

## Unklar: 293 Fundstellen, 279 Schlüssel

Alles, dessen Leser sich statisch nicht eindeutig zuordnen lässt. Die Zeilen stehen in der TSV mit `kategorie = unklar` und dem Grund in `bemerkung`:

```sh
awk -F'\t' 'NR>1 && $3=="unklar" {print $10"\t"$1"\t"$11}' $T | sort
```

| Grund | Fundstellen | Schlüssel | Herkunft |
|---|---:|---:|---|
| **MIME-/Typ-Schlüssel**, Name zur Laufzeit gebildet (`mime.<Typ>`, `ThemeImage.typeIcon`); Ressourcen-Provider zeigen sie in Tabellen und Bäumen, beide UIs | 125 | 123 | 108 Bild, 17 FA |
| **Lesestellen nur in generischem Java oder Konfiguration** (Bild- und Ressourcen-Provider wie `DefaultBreadcrumbTreeImageProvider`, `AttributeImageProvider`, `DefaultTreeTableImageProvider`, `JavaFieldResourceProvider`; `top-logic.config.xml` mit Kommando-Icons), 102 der Lesestellen in `com.top_logic` | 103 | 99 | 46 FA, 35 Bild, 22 tl-icon |
| **Keine Lesestelle gefunden**, der Schlüssel wird vermutlich zur Laufzeit zusammengesetzt oder nur in Kundenkonfiguration gelesen (Demo-Schlüssel, `ICON_*`-Konstanten) | 47 | 45 | 23 FA, 21 Bild, 3 tl-icon |
| **Java-Literale** in Dateien ohne Classic-/React-Merkmal (`CoverageStatusResourceProvider`: vier `cssIcon("bi bi-…")`, `FormattedDefault` u. a.) | 13 | 8 | 8 FA, 4 BI, 1 Bild |
| Zustandsvarianten (`_DISABLED`, `_ACTIVE`, Suffix zur Laufzeit), Kommando-Schlüssel (`tl-model-search.command.*`), Typ-Schlüssel (`<Modell>.<Typ>`) | 5 | 4 | 4 FA, 1 tl-icon |

Der erste Block ist der größte: das sind die Typ-Icons (Dateitypen, Modelltypen), die React-Tabellen über den Ressourcen-Provider zeigen, ohne dass ein Schlüsselname im Quelltext steht.

## Werte ohne Lucide-Zuordnung

Unter den 379 sicheren Werten fehlt 30 die Zuordnung:

* **Seit Erhebung 1 neu, nicht bewertet (12):** `bi-123`, `bi-app-indicator`, `bi-bookmark-check`, `bi-currency-exchange`, `bi-grid-3x2-gap`, `bi-hand-index`, `bi-hr`, `bi-layout-sidebar-reverse`, `bi-person-lines-fill`, `bi-person-x`, `bi-text-paragraph`, `fa-images`.
* **Erhebung 1: keine Entsprechung (5):** `bi-segmented-nav`, `bi-ui-radios`, `bi-node-plus`, `fa-dropbox`, `fa-leave`.
* **Erhebung 1: dort nur ohne produktive Nutzung, nicht bewertet (3):** `bi-dash-lg`, `bi-envelope`, `bi-eye-slash`.
* **Bild (9):** `/images/appLogo.svg` und acht Flaggen `/images/federalstates/*.svg` (Demo-Modell `DemoTypes.model.xml`). Keine Icons im Sinn des Sets, sondern Logo und Illustration. Der Abgleich ist nur eine Zuordnung, die Frage Icon oder Bild entscheidet die Erhebung 2.
* **sonstiges (1):** `ri-links-line` (`css:ri-links-line`, ein Remix-Icon-Name im Demo-View `comment-composer.view.xml:32`, keine der beiden Bibliotheken).

Unter `unklar` fehlt 24 von 245 Werten die Zuordnung, in F 15 von 76.

## Grenzen der Methode

* **Zur Laufzeit gebildete Namen** sieht die Suche nicht: `"/beacon/" + key`, `mime.` + Typ, `_DISABLED`-Suffixe, Kommando-IDs, Klassifikator-Namen. Dasselbe gilt für Ausdrücke in TLScript (`icon(if($x, 'css:bi bi-flag', …))`): gezählt werden die Literale im Ausdruck, nicht das, was zur Laufzeit herauskommt. Sie landen in `unklar` oder bleiben Classic-only, wenn kein Leser sichtbar ist.
* **Die Leserzuordnung ist eine Heuristik** über Importe und Modulnamen (Regel 3). Ein Schlüssel kann im Quelltext nur in Classic-Dateien stehen und zur Laufzeit trotzdem in einer React-Ansicht erscheinen, etwa über eine Ressourcen- oder Kommando-Konfiguration. Das erklärt den großen Block `unklar`.
* **Kunden- und Laufzeitdaten** fehlen: Icons, die ein Benutzer in der Icon-Auswahl gewählt und in Modelldaten gespeichert hat, und Kundenkonfiguration sind nicht im Repo.
* **Fundstellen, nicht Schlüssel.** Ein Schlüssel mit `@DefaultValue` und Theme-Überschreibung ergibt zwei Zeilen in C; die Theme-Varianten `core` und `coreSidebar` werden nicht gegeneinander aufgelöst.
* **`@TypeIcon` (81)** steht an View-Elementen; gelesen von Designer und Konfigurationsansicht. Ob die Classic-Konfigurationsmaske sie ebenfalls zeigt, ist nicht belegt, deshalb `unbekannt`.
* **Nicht gezählt:** XML-Kommentare, Javadoc und `.properties`-Dokumentation, Tests (`src/test`, `*.test.*`, `*test-support*`, Test-Module), das Migrationsprotokoll `kbase/migration` (`Ticket_27517_…` enthält `icon("css:far fa-user")`, der Leser ist die Migration, das Ergebnis steht in `extension.Contacts.model.xml`), Logos und Illustrationen als Pfad im Attribut `logo=`/`resource=` (`demo-logo.svg`, `no-picture.svg`), das Inline-SVG `toplogic-wordmark.ts`, die `.svg`-Dateien selbst und Werte mit den Präfixen `i18n:`, `mime:`, `large:` ohne Glyphnamen.
* **Kategorie G** ist keine der vorgegebenen Kategorien: Konfiguration der React-Module (`WEB-INF/conf`, `autoconf`), die React-Elemente einstellt (`icon=`/`image=` an `nav-item`, `generic-command` und Verwandten). Der Leser ist eindeutig React, nur die Kategorie fehlte; die Entscheidung, ob G zu B gehört, liegt beim Auftraggeber.
* **Specimen** zählt nur `tl-design-system/src/**/*.spec.html`; die Zahl 362 sind Token-Vorkommen, nicht Dateien.
