Veranstaltungen können aus maschinenlesbaren Feeds in dansal importiert werden. Diese Seite beschreibt, welche Formate dansal liest, wie die Felder des jeweiligen Formats auf eine Veranstaltung abgebildet werden und worauf bei der Auswahl zu achten ist.

Der eigentliche Ablauf – Abruf, Deduplikation, Vorlagen, Vorschau – steht auf [Veranstaltungsimport](Veranstaltungsimport), die Zuordnung der Felder in der Datenbank auf [Datenstruktur](Datenstruktur). Umgekehrt beschreibt [Veranstaltungsexport](Veranstaltungsexport), wie Veranstaltungen aus dansal wieder herausgelangen.

## Formate im Überblick

| Format | MIME-Typ | Status | Wann sinnvoll |
|---|---|---|---|
| **iCal** (RFC 5545) | `text/calendar` | unterstützt | Fast immer die beste Wahl: ein Standard, den praktisch jede Terminverwaltung und jede Kalender-App von Hause aus mitbringt. |
| **RSS / Atom** | `application/rss+xml`, `application/atom+xml` | unterstützt | Nachrichten-Feeds, die eine Terminerweiterung mitbringen |
| **JSON** – drei konkrete Systeme | `application/json` | unterstützt | Nur wenn die eigene Website auf Gancio, WordPress „The Events Calendar" oder folkdance.page läuft |
| **jCal** (RFC 7265) | `application/calendar+json` | **geplant**, siehe [#1377](https://github.com/ademant/dansal/issues/1377) | Das JSON-Gegenstück zu iCal; dansal kann es bereits ausgeben, aber noch nicht einlesen |

Zwei Punkte, die oft falsch eingeschätzt werden:

* **„JSON" ist in dansal kein Format, sondern der Oberbegriff für drei fest verdrahtete Systeme.** Eine beliebige `events.json` wird nicht erkannt – es muss eine der drei unten beschriebenen Schnittstellen sein.
* **Anmeldedaten werden nicht gespeichert.** dansal ruft Feed-URLs grundsätzlich anonym ab, mit SSRF-Schutz gegen interne Adressen (siehe [Architektur](Architektur)). Quellen, die eine Anmeldung verlangen, können nicht als Feed eingetragen werden – auch nicht die eines eigenen Nextcloud- oder CalDAV-Servers.

## iCal

### Beispiel

Eine iCal-Datei mit den Feldern, die von dansal ausgewertet werden:

```
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//FolkClub Berlin//Balfolk Tanzabend//DE
BEGIN:VEVENT
UID:20260915-balfolk-berlin-001@folkclub.example
DTSTART;TZID=Europe/Berlin:20260915T193000
DTEND;TZID=Europe/Berlin:20260915T230000
SUMMARY:Balfolk Tanzabend mit Live-Musik
DESCRIPTION:Monatlicher Balfolk-Abend mit wechselnden Musikgruppen.\n\nEintritt: 12 €
LOCATION:FolkClub Berlin, Musterstraße 42, 10117 Berlin
GEO:52.5235;13.4015
URL:https://folkclub-berlin.de/events/2026-09-15
CATEGORIES:bal-folk
RRULE:FREQ=MONTHLY;BYDAY=3TU
END:VEVENT
END:VCALENDAR
```

### Feldzuordnung

| iCal-Feld | dansal-Feld | Anmerkung |
|---|---|---|
| `SUMMARY` | Titel | Pflicht. Termine ohne Titel werden übersprungen. |
| `DTSTART` / `DTEND` | Start / Ende | Pflicht. `TZID` wird ausgewertet, `DURATION` greift, wenn `DTEND` fehlt |
| `RRULE` | mehrere Termine | Wiederholungen werden bei jedem Import neu berechnet, nicht gespeichert. Jede Ausprägung behält eine eigene abgeleitete Kennung, damit sie sich nicht gegenseitig überschreiben |
| `UID` | eindeutige Kennung | Stufe 1 der Deduplikation (siehe [Veranstaltungsimport](Veranstaltungsimport#deduplikation)) |
| `URL` | Veranstaltungs-URL | Stufe 2 der Deduplikation |
| `DESCRIPTION` | Beschreibung | Markdown und HTML-Tags bleiben erhalten |
| `CATEGORIES` | Tags | Bestimmen mit die Veranstaltungsart (siehe unten) |
| `LOCATION` | Ort | Wird gegen gespeicherte Orte und deren Aliase abgeglichen; ein nicht bekannter Name legt einen neuen Ort an |
| `GEO` | Koordinaten | `GEO:52.5235;13.4015` |
| `STATUS` | abgesagt | `STATUS:CANCELLED` |
| `ORGANIZER` | Kontakt-E-Mail | |

Apple-Capability-URLs (`APPLE-STRUCTURED-LOCATION`) werden ebenfalls ausgewertet; sie liefern bei vielen Systemen präzisere Adressen als der reine `LOCATION`-Text.

**Tags steuern die Veranstaltungsart.** `CATEGORIES` werden zu Tags, und aus den Tags leitet dansal ab, ob es sich um einen Ball, einen Workshop oder ein Festival handelt:

| Tags | Art |
|---|---|
| `bal-folk`, `fest-noz` | Ball |
| `workshop`, `dance-workshop`, `musician-workshop`, `music-course` | Workshop |
| `festival` | Festival |

Alternativ kann eine Quelle alle Termine auf eine Art festlegen (Feld „Art" bzw. Tags der Quelle), und über **Kategorien filtern** (`category_filter`) werden nur Termine importiert, deren `CATEGORIES` auf eine vorgegebene Liste passen – nützlich, wenn ein Kalender Balls und Kurse oder Proben mischt.

## RSS und Atom

Feed-Reader-Formate funktionieren, tragen aber nur die Felder, die das jeweilige System als Terminerweiterung mit ausliefert. Die Zuordnung ist deshalb lückenhafter als bei iCal.

### Feldzuordnung RSS

| Feld | dansal-Feld | Anmerkung |
|---|---|---|
| `title` | Titel | Pflicht |
| `eventStart`, `startDate`, `dc:date`, `pubDate` | Start | **Reihenfolge der Prüfung** – der erste belegte Wert gewinnt |
| `eventEnd`, `endDate` | Ende | Fehlt das Ende, wird der Start + 2 Stunden angenommen |
| `guid`, `link` | eindeutige Kennung | Fehlt auch der `guid`, wird aus Feed-URL und Titel ersetzt konstruiert |
| `description` | Beschreibung | |
| `category` | Tags | |
| `link` | Veranstaltungs-URL | |

Atom wird mit derselben Logik gelesen; der Eintragstitel und `link` kommen aus den jeweiligen Atom-Elementen (`published`/`updated` als Datum).

### Wichtige Einschränkung

**Ein reiner Nachrichten-Feed ist als Veranstaltungsquelle ungeeignet.** Fehlen die Terminerweiterungen, wird auf `pubDate` zurückgefallen, und jeder Beitrag wird als Veranstaltung mit Start = Veröffentlichungszeitpunkt und Ende = Start + 2 Stunden angelegt. Vor dem Einrichten sollte deshalb immer die Vorschau geprüft werden – sie zeigt genau das, was importiert würde.

RSS-Felder enthalten **keine Ortsangabe**. Der Ort muss bei jeder Veranstaltung von Hand nachgetragen werden; außer der Quelle zugeordnete Ortseinträge aus [Veranstaltungsimport](Veranstaltungsimport) greifen daher nicht.

## JSON: die drei Systeme

dansal erkennt an der URL, welches der drei Systeme gemeint ist, und probiert sie in dieser Reihenfolge durch: **Gancio → The Events Calendar → folkdance.page**. Passt keine, wird folkdance.page angenommen. Eine eigene JSON-Datei wird nicht erkannt.

### Gancio

Erkannt an einer URL mit `gancio`; die Schnittstelle ist die `/api/events`-Liste des Systems.

| Feld | dansal-Feld |
|---|---|
| `title` | Titel |
| `start_datetime`, `end_datetime` | Start / Ende (Unix-Zeitstempel) |
| `tags` | Tags |
| `place.name`, `place.address` | Ort |
| `place.latitude`, `place.longitude` | Koordinaten |
| `multidate` | mehrtägige Termine werden anhand des übergeordneten Eintrags zusammengeführt |
| `online_locations` | rein Online: es wird kein Ort angelegt |

### WordPress „The Events Calendar" (TEC)

Erkannt an einer URL mit `wp-json/tribe/events` oder `wp-json/the-events-calendar`. Die Schnittstelle ist paginiert; dansal liest alle Seiten mit 50 Einträgen pro Abruf, eine Vorschau dagegen nur die erste Seite.

| Feld | dansal-Feld | Anmerkung |
|---|---|---|
| `title`, `description` | Titel, Beschreibung | Die Beschreibung wird von HTML auf reinen Text reduziert |
| `start_date`, `end_date` | Start / Ende | Zeit **ohne** Zeitzone – steht sie in `timezone` (IANA), wird sie darauf bezogen, sonst als UTC interpretiert |
| `timezone` | Zeitzone | IANA-Name, z. B. `Europe/Berlin` |
| `venue.venue`, `venue.address`, `venue.city`, `venue.zip` | Ort | Ein nicht gesetzter Ort kommt als leere Liste statt als Objekt |
| `categories[].name` | Tags | |
| `cost` | Eintrittspreise | |
| `organizer[].organizer` | Organisation | |

### folkdance.page

Erkannt an einer URL mit `folkdance.page` und der Endung `.json`.

| Feld | dansal-Feld | Anmerkung |
|---|---|---|
| `name`, `details` | Titel, Beschreibung | |
| `start`, `end` | Start / Ende | RFC 3339 mit Offset. Nur als Rückfall: `start_date`/`end_date` als reines Datum |
| `city`, `state`, `country` | Ort | Bei einem reinen Enddatum wird das Tagesende angenommen, damit mehrtägige Termine eine plausible Dauer bekommen |
| `styles` | Tags | |
| `price` | Eintrittspreise | |
| `workshop`, `social`, `cancelled` | Art, abgesagt | |

Weitere Felder der folkdance-Quellen wie `bands` und `callers` werden derzeit nicht übernommen.

## jCal (geplant)

[jCal](https://datatracker.ietf.org/doc/html/rfc7265) ist das JSON-Gegenstück zu iCal: derselbe Kalender, als JSON-Array statt als Text ausgedrückt. dansal **gibt** jCal bereits aus – eine andere dansal-Instanz oder jeder Client, der den passenden `Accept`-Header sendet, erhält jede Veranstaltungsübersicht in diesem Format. Eingelesen werden kann es noch nicht; die Umsetzung ist als [#1377](https://github.com/ademant/dansal/issues/1377) vorgesehen.

Warum das sinnvoll wäre: jCal liefert exakt dieselben Felder wie iCal, weil es dieselbe Datenquelle abbildet. Damit kämen Deduplikation, Wiederholungen, Zeitzonen, Kategorien und Ortsauflösung automatisch mit, ohne eine zweite Zuordnungstabelle pflegen zu müssen. Der Aufwand beschränkt sich im Wesentlichen darauf, einen `Accept`-Header mitsenden zu können und das Format in die Importweg-Varianten einzuhängen.

Offen ist noch die praktische Frage, ob genügend Systeme jCal überhaupt ungeschützt anbieten: CalDAV-Server wie Nextcloud verlangen für ihre Kalendersammlungen grundsätzlich eine Anmeldung. Da dansal keine Anmeldedaten speichert, hilft jCal nur dann weiter, wenn eine Quelle es auch anonym ausliefert.

## Gemeinsame Regeln

Unabhängig vom Format gilt:

* **Vergangene Termine werden nicht importiert.** Liegt das Ende vor dem Abrufzeitpunkt, wird der Termin übersprungen.
* **Ohne verwertbaren Termin gibt es keine Quelle.** Wird kein einziger Termin erkannt, lehnt dansal den Vorschlag ab (siehe [Veranstaltungsimport](Veranstaltungsimport#anonymer-feed-vorschlag)).
* **Ort und Art kommen meist nicht aus dem Format.** Ort, Organisation, Tags und eine Vorlage für wiederkehrende Angaben (Eintritt, Anfahrt, Beschreibung) werden an der Quelle hinterlegt und bei jedem Import auf jeden Termin angewendet. Das ist der vorgesehene Weg, die formatspezifischen Lücken zu schließen.
* **Deduplikation ist formatübergreifend** und arbeitet in fünf Stufen – erst UID, dann URL, dann Ort plus Zeitpunkt, dann Titel plus Zeitpunkt, zuletzt ein markierter Prüffall. Details in der [Übersicht zur Deduplikation](Veranstaltungsimport#deduplikation).
* **Anmeldedaten gibt es nicht.** Feeds werden ausschließlich anonym und SSRF-geschützt abgerufen; eigene CalDAV-/Nextcloud-Kalender ohne öffentlichen Link können nicht importiert werden.

## Siehe auch

* [Veranstaltungsimport](Veranstaltungsimport) – Ablauf, Deduplikation, Vorlagen, Vorschlag ohne Konto
* [Veranstaltungsexport](Veranstaltungsexport) – Abo-Links und Ausgabeformate von dansal
* [Datenstruktur](Datenstruktur) – wie Veranstaltungen, Orte und Organisationen in der Datenbank zusammenhängen
