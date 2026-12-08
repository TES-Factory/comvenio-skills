# Eventseite frei gestalten

Für ein einzelnes Event (Fest, Jubiläum, Turniertag) kann die öffentliche Seite
statt des Design-Studios ein eigenes **Gerüst** zeigen: HTML und CSS des Vereins
mit Platzhaltern, die Comvenio mit echten Daten des Events füllt.

> **Noch nicht für Vereine freigegeben.** Die Action `cai.event.35.page_scaffold`
> ist auf der Produktivumgebung zurzeit gesperrt und läuft nur auf der
> Testumgebung von Comvenio. Prüfe zuerst mit `comvenio action list --json`, ob
> sie sichtbar ist. Fehlt sie oder lehnt Comvenio mit `scaffold_writes_disabled`
> ab, sage das offen und gestalte die Seite in der Web-App:
> **Event → Planner → Design-Studio**. Kein anderer Weg führt daran vorbei.

Voraussetzung ist das Recht, das Event zu verwalten (`manage_events`). Öffentlich
sichtbar wird das Gerüst nur bei einem öffentlichen, bestätigten Event.

## 1. Ablauf

```text
Event lesen → Gerüst lesen → Entwurf → Vorschau → Freigabe → Speichern (studio) → Umschalten → ansehen
```

1. **Lesen.** Ohne Gerüst antwortet Comvenio mit `scaffold_not_found`.

   ```bash
   comvenio action call cai.event.02.show --input '{"event_id":"<event-id>"}' --json
   comvenio action call cai.event.35.page_scaffold \
     --input '{"operation":"show","event_id":"<event-id>"}' --json
   ```

   Die Antwort nennt `scaffold` (Modus, HTML, CSS, Slots), `warnings` und `etag`.
   Ein vorhandenes Gerüst vor jeder Änderung als Datei sichern.

2. **Vorschau.** Sie speichert nichts an der Seite und braucht keine Bestätigung.

   ```bash
   comvenio action call cai.event.35.page_scaffold --input @vorschau.json --json
   ```

   `vorschau.json` enthält `operation: "preview"`, `event_id`, `html`, `css`,
   `slots` und `ttl_hours` (höchstens 24, ohne Angabe 30 Minuten). Die Antwort
   nennt den Pfad `url`; er gehört an die Adresse der Web-App. **Der Link öffnet
   die Vorschau ohne Anmeldung:** nur an die Personen geben, die freigeben sollen,
   nirgends speichern. Widerrufen mit `"operation":"preview_revoke"` und
   `preview_id`. Manche Abschnitte (etwa `event.anmeldung`) zeigen in der Vorschau
   nur „In der Vorschau nicht verfügbar“; das ist kein Fehler.

3. **Speichern (kritisch).** Neu mit `"create": true`, ein vorhandenes Gerüst mit
   `"expected_etag": "<etag aus show>"`. Immer mit `"mode": "studio"`, dann ändert
   sich für Besucher noch nichts.

   ```bash
   comvenio action call cai.event.35.page_scaffold --input @festseite.json --json
   # Antwort enthält preview_id und confirmation_token
   comvenio action confirm \
     --preview-id <preview-id> \
     --confirmation-token <confirmation-token> \
     --idempotency-key <idempotency-key>
   ```

4. **Umschalten (kritisch), erst nach ausdrücklicher Freigabe.**

   ```bash
   comvenio action call cai.event.35.page_scaffold \
     --input '{"operation":"mode","event_id":"<event-id>","mode":"scaffold","expected_etag":"<etag>"}' --json
   ```

   Danach wie oben bestätigen. Zurück geht es jederzeit mit `"mode":"studio"`; das
   Gerüst bleibt gespeichert. `"operation":"delete"` nur auf ausdrücklichen Wunsch.

5. **Ansehen** bei 390 und 1440 px, abgemeldet: Verhalten der Links, Neuladen,
   leere Bereiche, Lesbarkeit.

Meldet Comvenio `scaffold_version_conflict`, hat jemand anderes geändert: neu
lesen, Unterschiede zeigen, nicht blind überschreiben.

## 2. Gerüst und Slots

- `html` ist das Layout, `slots` sagt, was in jeden Platzhalter kommt. Jedes
  `data-slot="name"` braucht genau einen Eintrag und umgekehrt.
- **Sichtbarer Text steht in Slots, nicht fest im HTML.** Ausnahme: Text innerhalb
  der Vorlage eines Datenankers („Jahre“, „Das Programm folgt.“).
- Links und Bilder nur als Slot oder Datenanker.
- Höchstens 60 Slots, Namen aus `a-z`, `0-9`, Bindestrich. HTML bis 64 KiB, CSS bis
  32 KiB.
- `section` und `article` bekommen ein `aria-label` oder eine Überschrift.

| Slot | `config` |
|---|---|
| `heading` | `text` |
| `text` | `content` |
| `link` | `label`, `href` (`https:`, `mailto:`, `tel:` oder auf dieser Seite `#…`, `?…`, `/…`), `new_tab` |
| `image` | `file_id` einer öffentlichen Datei des Vereins, `alt`, `credit` |
| `event.…` (ganzer Abschnitt) | leer oder `title` |
| `data` (Datenanker) | `source` und Filter |

Ganze Abschnitte: `event.anmeldung`, `event.uebersicht`, `event.programm`,
`event.turniere`, `event.bereiche`, `event.gelaendeplan`, `event.wetter`,
`event.sponsoren`, `event.news`, `event.gaeste-feed`, `event.galerie`,
`event.dj-mode`, `event.kontakte`, `event.speisekarten`, `event.festkopf`,
`event.fest-grussworte`, `event.fest-rollen`, `event.festzug`,
`event.gastvereine`, `event.fest-anreise`, `event.fest-faq`.

**Abschnitt oder Datenanker?** Alles zum Mitmachen (Anmeldung, Galerie, Momente,
Musikwünsche, Karte) ist ein ganzer Abschnitt. Was nur gezeigt wird und eigenes
Aussehen braucht, ist ein Datenanker.

## 3. Datenanker

Das Element mit `data-slot` enthält die Vorlage, der Slot nennt die Quelle:
`{"kind":"data","config":{"source":"program","limit":20}}`.

| Markierung | Wirkung |
|---|---|
| `data-repeat` | dieses eine Element je Listeneintrag wiederholen (bei Listen Pflicht) |
| `data-leer` | erscheint, wenn die Liste leer ist |
| `data-field="feld"` | Feld als Text |
| `data-format` | `datum`, `datum-lang`, `tag-monat`, `tag`, `monat-kurz`, `wochentag-kurz`, `uhrzeit`, `relativ`, `zahl`, `text` |
| `data-wenn="feld"` | Element nur zeigen, wenn das Feld gefüllt ist |
| `data-bild="feld"` | Bild (auf `img`), nur öffentliche Dateien von Comvenio |
| `data-link="feld"` | Link (auf `a`) |

| Quelle | Art | Felder | Filter |
|---|---|---|---|
| `event` | einzeln | `title`, `start`, `end`, `location`, `description` | |
| `registration` | einzeln | `deadline` (nur die Frist; die Anmeldung selbst ist `event.anmeldung`) | |
| `program` | Liste | `title`, `description`, `start`, `end`, `time_label`, `area`, `tournament_label`, Bild `image`, Link `tournament` | `limit` ≤ 100, `area_id` |
| `areas` | Liste | `name`, `public_description` | `limit` ≤ 50 |
| `contacts` | Liste | `name`, `role`, `phone`, `email`, `notes` | `limit` ≤ 20 |
| `sponsors` | Liste | `name`, Bild `logo`, Link `website` | `limit` ≤ 30, `tier` |
| `festival_head` | einzeln | `festival_kind`, `anniversary_years`, `founding_year`, `motto`, Bild `logo` | |
| `greetings` | Liste | `author_name`, `author_title`, `text`, Bild `photo` | `limit` ≤ 12 |
| `festival_roles` | Liste | `role`, `display_name`, `title` | `limit` ≤ 40 |
| `guest_clubs` | Liste | `name`, `parade_position`, `logo_credit`, Bild `logo` | `limit` ≤ 100 |
| `parade` | einzeln | `start`, `assembly_text` | `day_event_id` |
| `parade_groups` | Liste | `position`, `kind`, `name` | `day_event_id`, `limit` ≤ 200 |
| `travel` | einzeln | `address`, `directions`, `parking`, `bus_parking`, `public_transport`, `shuttle`, `accessibility`, `accommodation` | |
| `faq` | Liste | `question`, `answer` | `limit` ≤ 40 |

- Der Anker zeigt, was Besucher auch im Abschnitt sähen, nie mehr. Eine leere Liste
  ist meist eine Frage der Freigabe: Kontakte brauchen die Sichtbarkeit
  „öffentlich“, Programmpunkte einen öffentlichen Bereich, Grußworte und Festrollen
  eine Einwilligung, Gastvereine ihre eigene Zustimmung. Das im Planner pflegen
  lassen, nicht im Gerüst nachbauen.
- `festival_head`, `greetings`, `festival_roles`, `guest_clubs`, `parade`,
  `parade_groups`, `travel` und `faq` brauchen ein Festprofil des Events.
- Wer `logo` aus `guest_clubs` zeigt, zeigt in derselben Vorlage auch
  `data-field="logo_credit"`.
- Höchstens 60 Elemente und 8192 Byte je Vorlage. `data-leer` gehört zu jeder Liste.

## 4. CSS

- Eigene Klassen mit Präfix (`.fest-…`), keine globalen Regeln auf `body` oder `*`.
- Keine Adressen Dritter (`url(…)`), kein `@import`, keine fremden Schriften.
- `@keyframes` nur auf oberster Ebene, Name aus `a-z`, `0-9`, Bindestrich (2 bis 41
  Zeichen); jede Animation endet nach höchstens 5 Sekunden, nie `infinite`.
- Einspaltig beginnen, Raster erst ab `@media (min-width:700px)`; Spalten als
  `minmax(0,1fr)`, damit lange Vereinsnamen das Telefon nicht sprengen.
- Bilder ohne Datei bleiben verborgen: Wer `display` auf ein `img` setzt, ergänzt
  `[hidden]{display:none}` für dieselbe Klasse.
- Bildunterschrift und Urhebervermerk bleiben sichtbar.
- Text und Hintergrund deutlich im Kontrast, Links mit sichtbarem `:focus-visible`.

## 5. Personendaten

Namen, Telefonnummern, Grußworte und Rollen stehen nie als fester Text im Gerüst.
Nur über Abschnitte und Datenanker wirkt ein Widerruf sofort. Öffentliche Kontakte
zeigen Name, Telefon und E-Mail allen Besuchern; vor dem Umschalten zeigen, wer
dort steht, und bestätigen lassen.

## 6. Vollständiges Beispiel

[`eventseite-beispiel.json`](eventseite-beispiel.json) ist eine ganze Festseite:
Kopf mit Jubiläum, Programm, Anmeldung, Gastvereine, Anreise, Fragen,
Ansprechpartner und Sponsoren. Sie besteht die Prüfung von Comvenio (geprüft auf
der Testumgebung am 2026-12-08). `<event-id>` einsetzen, Titel und Farben anpassen;
für die Vorschau `operation` auf `preview` setzen und `create` sowie `mode`
entfernen.

## 7. Wenn Comvenio ablehnt

| Meldung | Bedeutung |
|---|---|
| `scaffold_invalid: R1` | fester Text im HTML; in einen Slot verschieben |
| `scaffold_invalid: R2` | Link oder Bild außerhalb eines Slots |
| `scaffold_invalid: R3` | `data-slot` ohne Eintrag oder Eintrag ohne `data-slot` |
| `scaffold_invalid: data_source_unknown`, `data_field_unknown`, `data_filter_invalid` | Quelle, Feld oder Filter nicht aus der Tabelle |
| `scaffold_invalid: data_repeat_missing` | Liste ohne `data-repeat` |
| `scaffold_invalid: data_credit_missing` | Gastverein-Logo ohne `logo_credit` |
| `scaffold_invalid: data_template_altered` | die Vorlage enthält etwas, das die Bereinigung entfernt |
| `custom_css_rejected: pattern` | Adresse eines Dritten im CSS |
| `custom_css_rejected: motion_duration`, `keyframes_name` | Animation zu lang, endlos oder Name unzulässig |
| `scaffold_too_large` | HTML, CSS oder Slots zu groß |
| `scaffold_writes_disabled`, `design_check_unavailable` | nichts geschrieben: gesperrt oder Prüfung nicht erreichbar |
