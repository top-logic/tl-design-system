# U90 Benutzermenü: Ordnung, Kopf, System-Theme, Startseite als Schalter

Stand 01.12.2026. Ticket folgt, wenn das Ergebnis passt (bis dahin `Ticket #TBD-U90:`). Baut auf #30616 (!2557)
auf: eigener Branch und PR darauf, zweite Ebene der Kette.

## Anlass

Bernhards Review zu !2557 (leerer Icon-Platz) war der Anlass, das Menü als Ganzes anzusehen (Hendrik 01.12.: „wenn
wir das menü anfassen können wir es auch gleich noch etwas optimieren“). Heute:

```
Abmelden
──────────
Einstellungen
Meine letzten Änderungen
Sitzungsprotokoll
Auf dieser Seite beginnen
Persönliche Einstellungen zurücksetzen
──────────
Über diese Demo                (Overlay der Demo)
──────────
Sprache      Deutsch ›
Theme        System  ›
Darstellung  Normal  ›
```

Befunde: Abmelden ist der erste Fokus (riskantester Eintrag an der bequemsten Stelle); wer angemeldet ist, steht nur
am Auslöser; die meistgenutzten Einstellungen stehen zuletzt; „Zurücksetzen“ verwirft viel, steht aber gleichrangig
neben „Einstellungen“; „Auf dieser Seite beginnen“ sagt nicht, ob die Seite schon Startseite ist. Auf der Theme-Seite
liest sich „System“ wie ein weiteres Theme.

## Ziel

```
(GF)  Giulia Ferrante              ← Kopf, nicht wählbar
      gferrante
──────────
文 Sprache       Deutsch ›
◐ Theme          System  ›
▭ Darstellung    Normal  ›
──────────
📌 Auf dieser Seite beginnen  [  ]  ← Schalter
──────────
Einstellungen
Meine letzten Änderungen
Sitzungsprotokoll
──────────
Über diese Demo
──────────
Abmelden
```

Theme-Seite:

```
‹ Theme
──────────
◐ System
  Folgt dem Betriebssystem · Dunkel
──────────
☼ Hell
☾ Dunkel
□ Flach
◇ Glas
```

## Entscheidungen

1. **Reihenfolge der Beiträge eines Menüs:** `<command-sources>`, dann `<groups>`, dann `<commands>` (heute
   `<commands>`, Gruppen, Quellen). Die Befehle am Element selbst schließen das Menü ab. `<command-sources>` nutzt nur
   das Benutzermenü, kein anderes ausgeliefertes Menü hat Befehle und Gruppen zugleich; die Umstellung ändert sonst
   nichts Sichtbares. Abmelden bleibt in `<commands>` und steht damit zuletzt, auch hinter Gruppen, die ein Overlay
   ohne Position anhängt. (Abgelehnt: Abmelden als letzte Gruppe — ein Overlay ohne `config:position` landete dahinter.)
2. **Kopf mit Identität (Hendrik 01.12.: Avatar, Name, Login).** Neuer Eintragstyp `identity` im `MenuState`:
   `label` = Anzeigename, `value` = Login-Name; der Client zeichnet den Avatar aus `label` mit dem vorhandenen
   Part `Avatar` (Initialen und Farbe wie am Auslöser), Größe `medium`. Nicht wählbar, kein Fokusziel, steht vor
   allen anderen Einträgen, nur auf der ersten Ebene. Ist der Login-Name gleich dem Anzeigenamen (root ohne Namen),
   entfällt die zweite Zeile. Konfiguration am Menü: `identity-name` und `identity-login` nennen je einen Kanal; das
   Benutzermenü setzt `accountName` und einen neuen Kanal `accountLogin` (`currentUser().get(`tl.accounts:Person#name`)`).
   Ohne `identity-name` kein Kopf.
3. **„System“ abgehoben (Hendrik 01.12.: Trenner und Hinweis).** Die Themes bekommen die Clique `themes`, „System“
   keine: der vorhandene Trenner zwischen Cliquen steht nach „System“. Neues Feld `description` am Eintrag (zweite
   Zeile, Sekundärtext, gehört zum Namen des Eintrags per `aria-describedby`) und `descriptionDark` (gilt statt
   `description`, solange das Betriebssystem Dunkel bevorzugt). Der Server kennt die Vorliebe des Betriebssystems
   nicht (das Kopf-Skript löst sie im Browser auf); darum schickt er beide Fassungen: „Folgt dem Betriebssystem ·
   Hell“ / „… · Dunkel“ mit den Labels der beiden System-Themes, und der Client wählt mit
   `matchMedia('(prefers-color-scheme: dark)')`. Nicht `data-tl-mode`: das ist der Modus des greifenden Themes, nicht
   die Vorliebe des Betriebssystems (Plan-Review). Die Zeile „Theme System ›“ bleibt.
4. **„Persönliche Einstellungen zurücksetzen“ in den Dialog „Einstellungen“:** eigener Abschnitt am Ende des Reiters
   „Konto“, gebaut wie die Abschnitte unter „Sicherheit“ (Überschrift, ein Satz, Knopf), mit derselben Bestätigung.
   Aus dem Menü entfällt der Eintrag.
5. **Startseite als Schalter.** Neue Befehlsquelle `<start-page-commands/>` (wie `<table-view-commands/>`): ein
   Schalter „Auf dieser Seite beginnen“, an, wenn die aktuelle Seite die gespeicherte Startseite ist; ein Klick
   speichert oder vergisst sie. Der Zustand wird bei jedem Öffnen gelesen (Lieferant wie bei den Tabellen-Schaltern),
   also auch nach Navigation richtig. Schalter lassen das Menü offen; die Infomeldungen entfallen, der Schalter zeigt
   den Zustand. Eine Seite ohne Adresse bietet den Schalter nicht an. `RememberStartPageAction` bleibt für andere
   Verwendungen.
6. **Icons in Menüs:** In einem Menü, dessen Einträge Icons tragen, trägt jede Zeile eins — auch Wahlzeilen und
   Schalter. Die Regel „Befehle tragen ein Icon, Einstellungen nicht“ (`skalen.md`, Tabellen-Popover) gilt nur noch
   für Popover ohne Icon-Spalte.

## Vertrag und Adapter

`MenuState.Entry`: Typ `identity`; Felder `description`, `descriptionDark`. Der MUI-Adapter folgt (Kopf mit
`Avatar`, zweite Zeile als `secondary` von `ListItemText`). Migrationshinweis ins Ticket: ein ersetztes Menü, das
`identity` nicht kennt, zeigt den Kopf nicht; `description` ist optional.

## Fertig, wenn

- Benutzermenü der Demo zeigt die Ziel-Reihenfolge; Kopf mit Avatar, Name, Login; root ohne zweite Zeile.
- Theme-Seite: Trenner nach „System“, Hinweis mit dem greifenden Theme, wechselt mit der Vorliebe des Betriebssystems.
- Startseiten-Schalter an/aus, richtig nach Navigation und Reload; Menü bleibt offen.
- Zurücksetzen im Dialog „Einstellungen“, Reiter „Konto“, mit Bestätigung; nicht mehr im Menü.
- Tastatur: Kopf und Hinweis sind keine Fokusziele; Pfeile überspringen den Kopf.
- Gates: `npm test`, `npm run test:dom`, `lint-css`; Maven layout.react, layout.react.mui, layout.view mit Tests;
  `check-messages-en.sh`; Sichtprüfung hell/dunkel, normal/kompakt, 812 px Höhe.
- Doku: `app-shell.md`, `menu.contract.md`, `menu.spec.html`, `skalen.md`, `ui-durchgang.md` (U90), `STATUS.md`.
