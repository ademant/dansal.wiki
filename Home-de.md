# dansal Wiki

Willkommen im dansal Wiki! dansal ist ein umfassendes Kalender- und Event-Management-System mit leistungsstarken Importfunktionen. Merkmale des Kalenders:
- Darstellung auf einer Karte
- Umfangreiche Details konfigurierbar:
  - Gestaffelte Eintrittspreise
  - Typ (Ball, Workshop, Festival)
  - Tanzstil (Balfolk, Tango, Salsa etc.)
  - Mitbringbuffet oder Restaurant / Getränkeverkauf oder eigene Getränke
- Veranstaltungsorte lassen sich separat verwalten und sind in den Veranstaltungen sichtbar:
  - Parkplätze
  - Tanzboden
  - Barrierefreiheit
  - Koordinaten
- Schwarzes Brett für Mitfahrgelegenheiten / Tickettausch / Lost & Found etc.

Kernziel ist, den Veranstaltern möglichst wenig Orte zu bieten, worüber Veranstaltungen veröffentlicht werden. Wenn die eigene Webseite bereits Export von Veranstaltungen bietet, reicht es, diesen Link hier zu integrieren. Der Veranstalter muss dann nur noch die eigene Seite verwalten und neue Veranstaltungen werden automatisch hier dargestellt.

## Importmöglichkeiten

dansal unterstützt mehrere Importmethoden, um Tanzveranstaltungen zu integrieren:

### 1. Fetch-Quellen von bestehenden Kalendern
- Persistente externe Kalender-Feeds, z.B. eigener Webkalender mit iCal-Link
- Update-Erkennung, wenn sich z.B. die Uhrzeiten ändern.
- Geplante automatische Importe
- Typ-Auto-Erkennung (ical/folkdance-json)
- Organisations- und Tag-Zuweisung
- Manuelle Trigger-Fähigkeit

### 2. iCal-Import einzelner Veranstaltungen
- Standard-`.ics`-Datei-Upload über API
- Automatische Feldzuordnung (SUMMARY → Titel, DTSTART → Startzeit, etc.)
- Organisator-Erkennung und Organisationserstellung
- Bildanhang-Handhabung

### 3. Manuelles Anlegen
- Schnelles Erstellen mit Vorlagen

### 3. Folkdance.json-Import
- Spezialisiertes Format für Folktanz-Events
- Automatische Typenerkennung über HEAD-Anfrage
- Tag- und Organisationszuweisung
- Massenimport-Fähigkeit

### 4. API-basierter Import
- JSON-Erstellung einzelner Events
- JSON-Event-Serien (geteilter Titel/Ort, mehrere Daten)
- Massen-JSON-Array-Upload
- Automatische Deduplizierung über UID

## Für den Nutzer
Auf der Startseite wird eine große Karte mit den Veranstaltungen dargestellt, die in der ausgewählten Woche stattfinden. Diese sind tagesweise in der Tabelle darunter aufgelistet. Auf Mobilgeräte kann die Woche durch Wischen gewechselt werden; auf Desktop-Rechnern werden hierzu Pfeile verwendet. Zusätzlich ist rechts (nur Desktop) ein kleiner Monatskalender eingeblendet mit Markierungen für Tage, an denen Veranstaltungen stattfinden.

Ganz unten werden in einer Tabelle alle künftigen Veranstaltungen dargestellt. Dies kann über Land/Region/Ortsauswahl eingeschränkt werden.

Zu den Veranstaltungen werden hier die wichtigsten Informationen auch als Piktogramme eingeblendet. Über einen Link gelangt der Nutzer zu Detail-Informationen zu der Veranstaltungen, u.a. Zeitplan (wenn hinterlegt), Eintrittspreise und Link zur ursprünglichen Ankündigung auf Seiten des Veranstalters. Auf der rechten Seite ist eine kleine Karte, wo unterhalb ein kleines Icon zu einer Routenberechnung bei Openstreetmap führt.

Zu den Veranstaltungen lassen sich Nachrichten hinterlegen, z.B. Suche / Anbieten von Mitfahrgelegenheiten, Tickettausch und Weiteres. Die Nutzung erfordert aktuell noch die Angabe einer E-Mailadresse, zum Einen, um Spam-Einträge zu verhindern und zum Anderen, dass Kontakt hergestellt werden kann. Die EMail-Adresse wird nicht auf der Internetseite dargestellt. 
## Schnellstart

1. **Organisation einrichten**: Erstellen oder importieren Sie Ihr Organisationsprofil
2. **Events importieren**: Verwenden Sie eine der oben genannten Importmethoden
3. **Benachrichtigungen konfigurieren**: Richten Sie E-Mail-, Telegram- oder Matrix-Alarme ein
4. **Events veröffentlichen**: Machen Sie Events für die Öffentlichkeit sichtbar

## Hauptmerkmale

- Mehrkanal-Benachrichtigungen (E-Mail, Telegram, Matrix)
- Rollenbasierte Zugriffskontrolle (Admin, Benutzer, Publisher, Viewer)
- Geospatiale Event-Entdeckung
- ActivityPub-Föderationsunterstützung
- Umfassende Admin-CLI-Tools
- Mehrsprachige Oberfläche (8 Sprachen)

## Hilfe erhalten

- API-Dokumentation für technische Details prüfen
- `dansal_admin help` für CLI-Befehle verwenden
- Admin-Dokumentation für Einrichtungshinweise überprüfen