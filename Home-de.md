# dansal Wiki

Willkommen im dansal Wiki! dansal ist ein umfassendes Kalender- und Event-Management-System mit leistungsstarken Importfunktionen.

## Importmöglichkeiten

dansal unterstützt mehrere Importmethoden, um Ihre Events in das System zu bringen:

### 1. iCal-Import
- Standard-`.ics`-Datei-Upload über API
- Automatische Feldzuordnung (SUMMARY → Titel, DTSTART → Startzeit, etc.)
- RRULE-Unterstützung für wiederkehrende Events
- Organisator-Erkennung und Organisationserstellung
- Bildanhang-Handhabung

### 2. Folkdance.json-Import
- Spezialisiertes Format für Folktanz-Events
- Automatische Typenerkennung über HEAD-Anfrage
- Tag- und Organisationszuweisung
- Massenimport-Fähigkeit

### 3. API-basierter Import
- JSON-Erstellung einzelner Events
- JSON-Event-Serien (geteilter Titel/Ort, mehrere Daten)
- Massen-JSON-Array-Upload
- Automatische Deduplizierung über UID

### 4. Fetch-Quellen
- Persistente externe Kalender-Feeds
- Geplante automatische Importe
- Typ-Auto-Erkennung (ical/folkdance-json)
- Organisations- und Tag-Zuweisung
- Manuelle Trigger-Fähigkeit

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