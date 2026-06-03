# Importmethoden in dansal

dansal bietet mehrere Möglichkeiten zum Importieren von Events, die jeweils für verschiedene Anwendungsfälle und Datenquellen geeignet sind.

## 1. iCal-Import (`.ics`-Dateien)

Die universellste Importmethode, die das Standard-iCalendar-Format unterstützt.

### API-Endpoint
```
POST /api/v1/events
Content-Type: text/calendar
```

### Unterstützte Felder

| iCal-Feld | Wird zu | Hinweise |
|------------|---------|-------|
| `UID` | `uid` | Deduplizierungsschlüssel |
| `SUMMARY` | `title` | Event-Titel |
| `DESCRIPTION` | `description` | Event-Details |
| `DTSTART`/`DTEND` | `start_time`/`end_time` | Zeitstempel |
| `DURATION` | Wird zur Berechnung von `end_time` verwendet | Wenn DTEND fehlt |
| `LOCATION` | Standortname | Erstellt neuen Standort bei Bedarf |
| `GEO` | Standortkoordinaten | Breitengrad/Längengrad |
| `CATEGORIES` | `tags` | Event-Kategorisierung |
| `STATUS: CANCELLED` | `is_cancelled` | Abgesagt-Flag |
| `ORGANIZER` | Organisation | Finden/Erstellen von Organisation |
| `ATTACH` (Bild) | Event-Bild | Bildanhang |
| `RRULE` | Wiederkehrende Events | Automatisch erweitert |

### Beispielverwendung

```bash
curl -X POST \
  -H "Authorization: Bearer your_token" \
  -H "Content-Type: text/calendar" \
  --data-binary @events.ics \
  http://localhost:8000/api/v1/events
```

### Optionale Parameter

- `organization_id`: Weise alle importierten Events einer bestimmten Organisation zu
- `tags`: Füge zusätzliche Tags zu allen importierten Events hinzu

## 2. Folkdance.json-Import

Spezialisiertes Format für Folktanz-Events mit automatischer Erkennung.

### API-Endpoint
```
POST /api/v1/fetchurl
{
  "url": "https://example.com/folkdance.json",
  "type": "folkdance-json"
}
```

### Merkmale

- Automatische Typenerkennung über HEAD-Anfrage
- Spezialisierte Feldzuordnung für Folktanz-Events
- Massenimport mit Tag-Vererbung
- Organisationszuweisung

## 3. API-JSON-Import

Programmatische Event-Erstellung mit voller Kontrolle über alle Felder.

### Einzelnes Event
```json
{
  "uid": "einzigartige-id-123",
  "title": "Bal Folk",
  "description": "Wöchentlicher Folktanz",
  "start_time": "2026-05-15T20:00:00",
  "end_time": "2026-05-15T23:00:00",
  "has_ball": true,
  "has_workshop": false,
  "tags": ["bal-folk", "Köln"],
  "organization_id": 3,
  "musicians": [1, 2],
  "location": {
    "location": "Kulturzentrum",
    "address": "Hauptstr. 1",
    "zipcode": "10115",
    "town": "Berlin",
    "country": "Germany"
  }
}
```

### Event-Serie
```json
{
  "title": "Wöchentlicher Tanz",
  "has_ball": true,
  "tags": ["bal-folk"],
  "location": { "location": "Kulturzentrum" },
  "date": [
    {
      "description": "Woche 1",
      "start_time": "2026-05-15T20:00:00",
      "end_time": "2026-05-15T23:00:00"
    },
    {
      "description": "Woche 2",
      "start_time": "2026-05-22T20:00:00",
      "end_time": "2026-05-22T23:00:00"
    }
  ]
}
```

### Massenimport
```json
[
  {"title": "Event 1", "start_time": "2026-05-15T20:00:00"},
  {"title": "Event 2", "start_time": "2026-05-16T20:00:00"}
]
```

## 4. Fetch-Quellen (Persistente Feeds)

Speichern von externen Kalender-URLs für geplante Importe.

### Einzelne Quelle erstellen
```bash
curl -X POST \
  -H "Authorization: Bearer your_token" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/calendar.ics", "tags": ["bal-folk"], "organization": "Mein Club"}' \
  http://localhost:8000/api/v1/fetchurl
```

### Massenimport
```json
{
  "entries": [
    "https://example.com/feed1.ics",
    "https://example.com/feed2.ics",
    "bal-folk"
  ],
  "tags": ["Germany"],
  "organization": "Mein Tanzclub"
}
```

### Management-Endpunkte

- `GET /api/v1/fetchurl` - Liste alle Quellen
- `POST /api/v1/fetchurl/{id}/fetch` - Manueller Re-Import
- `POST /api/v1/fetchurl/fetch-all` - Import von allen Quellen

## Import-Workflow-Empfehlungen

### Für Event-Organisatoren
1. **Einmaliger Import**: Verwenden Sie iCal-Upload für bestehende Events
2. **Wiederkehrende Events**: Verwenden Sie das JSON-Event-Serien-Format
3. **Laufende Feeds**: Richten Sie Fetch-Quellen für automatische Updates ein

### Für Entwickler
1. **Programmatischer Zugriff**: Verwenden Sie die JSON-API für volle Kontrolle
2. **Massenoperationen**: Verwenden Sie das Array-Format für mehrere Events
3. **Automatisierung**: Verwenden Sie Fetch-Quellen mit geplanten Importen

### Für Migration
1. **Export aus altem System**: Holen Sie sich iCal- oder JSON-Export
2. **Testimport**: Probieren Sie es zuerst mit einem kleinen Batch
3. **Daten überprüfen**: Überprüfen Sie importierte Events vor der Veröffentlichung
4. **Automatisierung einrichten**: Konfigurieren Sie Fetch-Quellen für laufende Synchronisation

## Fehlerbehebung

- **Deduplizierung**: Events mit gleicher UID werden aktualisiert, nicht dupliziert
- **Organisationsanforderungen**: Benutzer müssen Org-Mitglieder sein, um für diese Org zu importieren
- **Berechtigungsfehler**: Überprüfen Sie Ihre Rolle (admin/benutzer/publisher/viewer)
- **Formatprobleme**: Validieren Sie Ihr iCal/JSON vor dem Import

## Best Practices

1. **UIDs verwenden**: Immer stabile UIDs für zuverlässige Updates verwenden
2. **Konsistente Tags**: Verwenden Sie standardisierte Tags für bessere Auffindbarkeit
3. **Zuerst testen**: Probieren Sie Importe mit kleinen Datensätzen vor der vollständigen Migration
4. **Imports überwachen**: Überprüfen Sie regelmäßig den Status der Fetch-Quellen
5. **Zuerst sichern**: Immer sichern vor größeren Importen