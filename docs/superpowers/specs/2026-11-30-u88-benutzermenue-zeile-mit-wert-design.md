# U88: Das Benutzermenü zeigt Wahlgruppen als Zeile mit Wert

Stand 30.11.2026. Entscheidung: `docs/skalen.md` „Das Benutzermenü zeigt Wahlgruppen als Zeile mit Wert (30.11., U88)“.
Basis im Code: Branch `CWS/CWS_30506_ui_pass_2_table_look_menu` (!2515, Menüeintrag als Schalter, Gruppe „Tabellen“).
Ticket: erst, wenn die lokale Umsetzung passt (Commits bis dahin `Ticket #TBD-U88:`).

## Problem

Das Benutzermenü (`user-menu.view.xml`, `<menu id="account-menu">`) stapelt jede Wahlgruppe aus `<command-sources>`
als Überschrift mit allen Alternativen: Sprache (3), Theme (5 in der Demo), Dichte (2), Tabellen (2). Zusammen mit
Abmelden, fünf Kontoeinträgen und „Über diese Demo“ sind es rund 22 Zeilen; bei 812 px Fensterhöhe erreicht man
„Tabellen“ nur durch Scrollen im Menü. Jede weitere Einstellung, die ein Modul beisteuert, macht es länger.

## Ziel

- Das Menü passt bei 812 px Fensterhöhe ganz auf den Schirm (rund 12 Zeilen) und wächst nicht mit jeder Einstellung.
- Was eingestellt ist, steht auf der ersten Ebene lesbar da („Theme   System ›“), ohne das Menü zu durchsuchen.
- Keine neue Menüform: der Eintrag mit Weg (`tl-menu__item--nav`, `__value`, `__chevron`) gab es bis 23.11.; er kommt
  zurück, jetzt im Menü selbst.

## Aussehen

Erste Ebene:

```
⇥ Abmelden
──────────────
⚙ Einstellungen
↺ Meine letzten Änderungen
▤ Sitzungsprotokoll
⚲ Auf dieser Seite beginnen
⟲ Persönliche Einstellungen zurücksetzen
──────────────
ⓘ Über diese Demo                    (Overlay der Demo)
──────────────
Sprache            Deutsch  ›
Theme              System   ›
Darstellung        Normal   ›
```

Die drei Wahlzeilen stehen ohne Überschrift in einem eigenen Abschnitt. Der Wert ist die Beschriftung der Alternative
in Kraft, leise (`text-secondary`), am Zeilenende vor dem Chevron; die Beschriftung gibt nach (Ellipse), Wert und
Chevron nicht. Kein Icon vor der Wahlzeile (Regel 19./20.11.: „Befehle tragen ein Icon, Einstellungen nicht“); trägt die erste Ebene Icons, hält die Wahlzeile vorn deren Platz frei, damit alle Beschriftungen fluchten (Nachtrag 30.11.).

Seite hinter einer Wahlzeile, im selben Menü an derselben Stelle:

```
‹ Darstellung
──────────────
Dichte
  Normal                 (in Kraft: stark)
──────────────
  Kompakt
Tabellen
  Zebrastreifen     [ ○]
  Spaltenlinien     [● ]
```

- Die Kopfzeile „‹ Titel“ ist ein Eintrag (Rückweg), darunter ein Trenner, dann die Gruppen der Seite mit ihren
  Überschriften und Einträgen wie heute (Alternative in Kraft mit `aria-current`, Schalter als `menuitemcheckbox`).
- Eine Seite mit nur einer Gruppe (Sprache, Theme) zeigt keine eigene Überschrift; der Titel nennt sie schon.
- Das Menü behält beim Blättern seine Breite: es wird nie schmaler, nur breiter, wenn eine Seite mehr Platz braucht
  (gemessen bei jedem Wechsel); die Höhe folgt dem Inhalt. Keine Maximalbreite. Es bleibt am Auslöser verankert.
- Übergang: kurzes seitliches Schieben über `duration`/`easing`-Tokens, unter `prefers-reduced-motion` ohne Bewegung
  (wie jede Bewegung des Pakets, CSS-only).

## Verhalten

| Handlung | Wirkung |
|---|---|
| Klick, Enter, Leertaste oder → auf einer Wahlzeile | Seite öffnet, Fokus auf der Alternative in Kraft, sonst auf dem ersten wählbaren Eintrag der Seite (Nachtrag 30.11.) |
| Klick oder Enter auf „‹ Titel“, ← auf der Seite | zurück zur ersten Ebene, Fokus auf der Wahlzeile, von der man kam |
| Escape auf der Seite | zurück zur ersten Ebene (wie ein Untermenü nach WAI-ARIA), Fokus auf der Wahlzeile |
| Escape auf der ersten Ebene | Menü schließt, Fokus auf den Auslöser (wie heute) |
| Alternative auf einer Seite wählen (Sprache, Theme, Dichte) | wirkt, **Menü bleibt offen** auf der Seite, die Alternative zeigt sich in Kraft (Nachtrag 30.11.) |
| Befehl der ersten Ebene wählen (Abmelden, Einstellungen, …) | wirkt, Menü schließt (wie heute) |
| Klick auf den Auslöser (Avatar) bei offenem Menü | Menü schließt (Nachtrag 30.11.; heute öffnet es sofort wieder) |
| Schalter umlegen (Zebra, Linien) | wirkt sofort, **Menü bleibt offen** auf der Seite, der Schalter zeigt den neuen Stand |
| Klick außerhalb | Menü schließt (wie heute) |
| Menü neu öffnen | immer auf der ersten Ebene |

Pfeil auf/ab, Pos1 und Ende wandern nur über die Einträge der gezeigten Ebene (die Rückweg-Zeile eingeschlossen).

Warum der Schalter das Menü offen lässt: auf der Seite „Darstellung“ stehen zwei Schalter; wer beide umlegt, müsste
sonst zweimal durch Menü und Seite. Eine Alternative beendet die Wahl, ein Schalter nicht (Konvention für
`menuitemcheckbox`). Gilt für jeden Schalter in jedem Menü, nicht nur auf Seiten.

## Konfiguration

In `<command-sources>` kommt ein Element `<page>`, das selbst Quellen enthält. Das Benutzermenü wird zu:

```xml
<command-sources>
	<page><language-commands/></page>
	<page><theme-commands/></page>
	<page>
		<label><en>Appearance</en><de>Darstellung</de></label>
		<density-commands/>
		<table-view-commands/>
	</page>
</command-sources>
```

- Der Titel einer Seite ist ihr `label`; fehlt er, der der einzigen Quelle („Sprache“, „Theme“).
- Der Wert ist die Beschriftung des ersten Eintrags in Kraft (`active`, kein Schalter) unter den Einträgen der Seite;
  hat keiner Kraft (nur Schalter), steht kein Wert da.
- Eine Seite, deren Quellen nichts beitragen (eine Sprache, ein Theme), fällt samt Zeile weg — dieselbe Regel wie
  für Gruppen heute.
- Keine Seite in einer Seite; mehrere Quellen ohne `label` sind ein Konfigurationsfehler.
- Quellen außerhalb einer `<page>` bleiben, was sie heute sind (Überschrift und Einträge in der ersten Ebene); ein
  Overlay eines Moduls kann eine Quelle direkt oder als Seite beitragen.

## Draht (`state.proto`, `MenuState`)

- `EntryType` bekommt `page`: ein Eintrag, der eine Seite öffnet. Er trägt `id`, `label` (Titel) und `value` (Wert,
  neu, optional). Die Liste bleibt flach: Überschriften, Trenner und Einträge der Seite folgen ihm und tragen im
  neuen Feld `page` seine `id` (Plan 30.11.: keine rekursive Nachricht in `state.proto`). Keine Seite in einer Seite.
- Die IDs der Einträge auf einer Seite bleiben `"<contributionIndex>:<commandName>"`; die Auswahl läuft unverändert
  über `ContextMenuOpener`. Eine Seite selbst hat keine ID auf dem Draht, die der Server bedient; Blättern ist
  Client-Sache.
- Damit ein Schalter das Menü offen lässt, schickt der Server nach der Auswahl eines Schalters den neuen Zustand der
  Einträge (`items`) statt `open = false`. Ob das ohne neue Nachricht geht oder `ContextMenuOpener` ein „neu
  zusammensetzen“ braucht, klärt der Plan am Code.

## Paket (`tl-design-system`)

- `menu.css`: `tl-menu__item--nav` mit `__value` und `__chevron` zurück (Stand vor `7e52647335`), dazu der Rückweg
  `tl-menu__item--back` (Chevron vorn, Titel in `tl-type-body-strong`) und die Seite (`tl-menu__page`,
  Übergang, `data-tl-state="entering"` o. ä. — Name im Plan gegen `lint-css` und die bestehenden Zustandswörter).
- `menu.contract.md`: Typ `page`, Felder `value`/`entries`, Tastatur der Tabelle oben, „Schalter lässt offen“.
- `menu.spec.html`: Benutzermenü erste Ebene, Seite „Darstellung“, hell/dunkel, normal/kompakt.
- Tests: Vertrag (`contracts-*`), Klassen-Gate; DOM-Gate (`npm run test:dom`): die Wahlzeile hält Wert und Chevron
  auf einer Linie und schneidet die Beschriftung ab, das Menü hält seine Breite beim Blättern.

## Engine

- `com.top_logic.layout.react`: `MenuEntry` (Typ `page`), `ContextMenuOpener` (Seiten zusammensetzen, Schalter lässt
  offen), `TLMenu.tsx` + `bridge/menu.tsx` (Blättern, Fokus, Tastatur), Vitest, `TestContextMenuOpener`,
  `TestControlStateSchema`.
- `com.top_logic.layout.view`: `AbstractMenuElement` (Quelle `<page>`, Titel, Wert), `user-menu.view.xml`,
  Kommentar dort, `TestMenuTriggerVisibility` o. ä.; JavaDoc → `messages_en` über `check-messages-en.sh`, Deutsch
  nachziehen.
- `com.top_logic.layout.react.mui`: der MUI-Menüadapter folgt dem Vertrag (Seite, Rückweg, Schalter offen).
- `tl-docs`: Artikel zum Menü/Benutzermenü nennt `<page>`.

## Fertig, wenn

1. `npm test`, `npm run test:dom`, `lint-css` grün; Maven `layout.react`, `layout.view`, `layout.react.mui` mit Tests
   grün; `check-messages-en.sh` grün.
2. Lokale Demo (`tl-demo-react`), hell und dunkel, normal und kompakt, bei 812 px Fensterhöhe: das Menü passt ohne
   Scrollen; jede Zeile der Tabelle „Verhalten“ per Maus und Tastatur geprüft; beide Schalter wirken ohne Reload in
   allen Tabellen und bleiben nach Reload; eine App mit einer Sprache zeigt keine Zeile „Sprache“.
3. Hendrik hat es lokal gesehen und sagt „passt“ — erst dann Ticket, Commits umschreiben, PR nach !2515.

## Nicht Teil davon

- Andere Menüs (Kontextmenüs der Tabelle, Entwicklung, Toolbar-Überlauf) bekommen keine Seiten; sie können `<page>`
  später nutzen.
- Die Sidebar-Rail, die dieselbe Anatomie liest, bleibt unverändert.
- Kein Umbau des Dialogs „Einstellungen“.
