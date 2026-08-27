Veranstaltungen können über verschiedene Pfade in die Datenbank gelangen:
* regelmäßig über einen iCal-/JSON-Feed
* einmalig über einen iCal-Link für eine einzelne Veranstaltung
* direkter Push über die REST-API, z. B. durch ein WordPress-Plugin
* manuelle Eingabe durch einen angemeldeten Nutzer
* anonymer Vorschlag ohne Benutzerkonto

Die ersten beiden Methoden sind für Veranstalter gedacht, die bereits eine eigene Website mit Terminverwaltung pflegen. Über iCal/JSON werden diese Termine hierher kopiert und stehen damit einem größeren Publikum zur Verfügung. Wird die Veranstaltung auf der ursprünglichen Website aktualisiert, wird die Änderung beim nächsten Import automatisch übernommen.

Kleinere Organisatoren, die keine Website mit Veranstaltungsmanagement nutzen, können ihre Termine direkt hier einpflegen und über ein iFrame auf der eigenen Seite einbetten.

Einzelne Veranstaltungen können außerdem anonym vorgeschlagen werden, ganz ohne eigene Website oder Benutzerkonto.

![](dansal_overview_import.jpg)

Der umgekehrte Weg – wie Veranstaltungen aus dansal wieder heraus- und in andere Kalender, das Fediverse oder fremde Webseiten gelangen – ist auf der Seite [Veranstaltungsexport](Veranstaltungsexport) beschrieben.

## iCal-/JSON-Feed für regelmäßige Importe

Intern als **Feed** bezeichnet, wird jeder Link verwaltet, über den regelmäßig neue Veranstaltungen veröffentlicht werden. Neben iCal wird auch JSON oder RSS als Format unterstützt – die Verarbeitung ist weitgehend identisch, lediglich für die Zuordnung der einzelnen Felder kommen je nach Format leicht angepasste Routinen zum Einsatz (siehe [Datenstruktur](Datenstruktur#ical-json-quellen-feeds) für die Felder eines Feeds).

Der Link führt zum Download einer Text-Datei, in der die Veranstaltungen maschinenlesbar beschrieben sind. Ein Import läuft dann so ab:

1. Download der Datei
2. Aufteilung in die einzelnen Veranstaltungen
3. Für jede Veranstaltung wird eine Datenstruktur erzeugt und mit den gelieferten Informationen gefüllt
4. Anhand des Ortsnamens wird ein bereits gespeicherter Ort gesucht (auch über hinterlegte alternative Namen/Aliase) und der Veranstaltung zugeordnet; wird keiner gefunden, wird ein neuer Ort angelegt
5. **Deduplikation** – es wird geprüft, ob diese Veranstaltung schon existiert, damit nichts doppelt importiert wird (siehe unten)
6. Informationen, die dem Feed zugeordnet sind (Organisation, Tanzstil, Tags, Vorlage) werden in die Veranstaltung eingepflegt
7. Je nach Ergebnis der Deduplikation wird eine neue Veranstaltung gespeichert, eine bestehende mit den Änderungen aus der Datei aktualisiert, oder der Eintrag zur manuellen Prüfung markiert

Alle Feeds können zeitgesteuert oder manuell neu eingelesen werden. Beim manuellen Einlesen erfolgt zunächst eine Vorschau. Wird darin ein Ort im Feed nicht automatisch zugeordnet, obwohl er in der Datenbank bereits existiert, kann die Zuordnung manuell korrigiert werden – der im Feed verwendete Ortsname wird dabei als Alias am Ort gespeichert, damit künftige Importe ihn automatisch wiedererkennen.

### Deduplikation

Damit ein und dieselbe Veranstaltung nicht mehrfach angelegt wird (z. B. weil sie bei jedem Feed-Durchlauf erneut geliefert wird), wird sie stufenweise mit bereits vorhandenen Veranstaltungen abgeglichen. Sobald eine Stufe einen Treffer liefert, werden die weiteren Stufen nicht mehr geprüft:

1. **Eindeutige Kennung (UID)** – enthält der Feed-Eintrag eine eindeutige ID, wird zuerst danach gesucht
2. **URL** – sonst wird nach einer bereits importierten Veranstaltung mit exakt derselben URL gesucht
3. **Ort + Uhrzeit** – sonst, sofern der Ort erkannt wurde: dieselbe Örtlichkeit und ein Startzeitpunkt innerhalb von ±3 Stunden gelten als dieselbe Veranstaltung, unabhängig vom Titel (Titel ändern sich über die Zeit oft, z. B. von „Programm folgt" zu einer bestätigten Band-Ankündigung)
4. **Titel + Uhrzeit** – konnte der Ortsname nicht auf einen Ort in der Datenbank abgebildet werden (z. B. bei einer nur stadtweiten Angabe im Feed), wird stattdessen nach gleichem Titel und Startzeitpunkt innerhalb ±3 Stunden gesucht
5. **Unsichere Fälle** – treffen auch diese Stufen nicht zu, wird die Veranstaltung neu angelegt, aber gemeinsam mit einer möglichen Dublette zur manuellen Prüfung markiert. Ein Administrator entscheidet dann über die vorhandene Zusammenführen-Funktion, ob beide Einträge zusammengehören

## REST API (Push statt Pull)

Während ein Feed von dansal aus regelmäßig abgeholt wird (Pull), lässt sich derselbe Datenbestand auch umgekehrt direkt über die REST-API befüllen (Push): Ein externes System meldet neue oder geänderte Veranstaltungen aktiv an dansal, statt darauf zu warten, dass dansal die nächste Feed-Aktualisierung abruft. Das ist z. B. der Weg, den das WordPress-Plugin **wp-dansal** nutzt, um Veranstaltungen aus einer WordPress-Terminverwaltung direkt in dansal zu übernehmen.

Für diesen Weg wird ein **Publisher-Konto** benötigt – ein Dienstkonto, das per API-Schlüssel statt per Login authentifiziert wird und Veranstaltungen für eine bestimmte Organisation anlegen/bearbeiten darf (siehe Rolle „Publisher" in der [Rollenübersicht](Home#rollenübersicht)). Damit ein Plugin dieses Konto nicht von Hand eingerichtet bekommen muss:

1. Ein Administrator erstellt einen speziellen **Publisher-Einladungslink**, gebunden an eine Organisation
2. Das Plugin löst diesen Link maschinell ein und erhält dabei automatisch ein neues Dienstkonto samt API-Schlüssel zurück – ganz ohne manuelle Einrichtung eines Kontos
3. Optional kann das Plugin dabei einen eigenen öffentlichen Schlüssel mitschicken; der API-Schlüssel wird dann für dieses eine Gerät verschlüsselt zurückgegeben, statt im Klartext zu übertragen
4. Mit dem API-Schlüssel als Bearer-Token kann das Plugin anschließend eigenständig Veranstaltungen anlegen, ändern und den Schlüssel bei Bedarf selbst erneuern oder widerrufen (z. B. beim Deinstallieren des Plugins)

## iCal-Import einer einzelnen Veranstaltung

Sowohl beim anonymen Vorschlag als auch als angemeldeter Nutzer lassen sich in einer leeren Veranstaltungsmaske über einen iCal-Link Daten importieren.

### iCal-Beispiel

Hier ein Beispiel für eine iCal-Datei mit den wichtigsten Feldern, die von dansal importiert werden:

```
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//FolkClub Berlin//Balfolk Tanzabend//DE
BEGIN:VEVENT
UID:20260827-balfolk-berlin-001@folkclub.example
DTSTART:20260915T193000
DTEND:20260915T230000
SUMMARY:Balfolk Tanzabend mit Live-Musik
DESCRIPTION:Monatlicher Balfolk-Abend mit wechselnden Musikgruppen. \n\nEintritt: 12 € (ermäßigt 8 €)\nOrt:Großer Saal\n\nMehr Infos: https://folkclub-berlin.de/events/2026-09-15
LOCATION:FolkClub Berlin, Musterstraße 42, 10117 Berlin
URL:https://folkclub-berlin.de/events/2026-09-15
ORGANIZER:mailto:info@folkclub-berlin.de
STATUS:CONFIRMED
END:VEVENT
END:VCALENDAR
```

**Wichtige Felder für den Import:**
- **UID**: Eindeutige Identifikation (wird für die Deduplikation verwendet)
- **DTSTART/DTEND**: Start- und Endzeitpunkt
- **SUMMARY**: Titel der Veranstaltung
- **DESCRIPTION**: Beschreibung (kann Markdown- oder HTML-Tags enthalten)
- **LOCATION**: Ortsangabe (wird mit bestehenden Orten abgeglichen)
- **URL**: Link zur Original-Veranstaltung
- **ORGANIZER**: Kontakt-E-Mail des Veranstalters Die Angaben aus der iCal-Datei werden vorausgefüllt, sodass nur noch die fehlenden Informationen von Hand ergänzt werden müssen.

Der Link zur iCal-Datei wird in der Veranstaltung gespeichert, sodass spätere Aktualisierungen erneut eingelesen und übernommen werden können.

## Manuelle Eingabe als angemeldeter Nutzer

Für angemeldete Nutzer gibt es mehrere Wege, eine neue Veranstaltung anzulegen:

1. **Leere Veranstaltung** – alle Informationen werden von Hand eingegeben bzw. zugeordnet
2. **Über eine Vorlage** – ein Teil der Angaben ist bereits vorausgefüllt
3. **Über die Organisation** – von der Verwaltungsseite eines Vereins aus wird die Veranstaltung direkt dieser Organisation zugeordnet angelegt
4. **Über den Ort** – analog dazu von der Verwaltungsseite eines Ortes aus

Diese Wege lassen sich auch kombinieren, da eine Vorlage selbst wiederum einer Organisation zugeordnet sein kann. Damit lassen sich z. B. wiederkehrende Lernabende oder Bälle einer Organisation über eine eigene, vorausgefüllte Vorlage schnell anlegen.

## Anonymer Vorschlag

Über die Vorschlagsseite wird der Besucher in einem sechsteiligen Formular durch die wichtigsten Angaben zu einer Veranstaltung geführt (Titel/Art, Datum/Eintritt, Ort/Raum, Details, Zeitplan, Kontakt). Da dieses Formular ganz ohne Konto erreichbar ist, ist es mehrschichtig gegen automatisierten Missbrauch abgesichert – siehe [Spamschutz](Spamschutz).

Der Vorschlag wird erst an die Administratoren weitergeleitet, wenn der anonyme Besucher mindestens eine funktionierende E-Mail-Adresse hinterlegt und verifiziert hat. Per E-Mail erhält er dazu zwei Links: einen zur Verifizierung und einen für spätere Änderungen.

Nach der Verifizierung wird die E-Mail-Adresse selbst sofort gelöscht, da sie nicht mehr benötigt wird. Der zweite Link zur anonymen Änderung bleibt bis zur Veranstaltung gültig – darüber kann der ursprüngliche Absender später noch Anpassungen vornehmen. Einzelne Änderungen müssen dabei jeweils erneut von einem Administrator freigegeben werden, damit darüber keine ungeprüften Spam-Links in Beschreibungstexten landen können.
