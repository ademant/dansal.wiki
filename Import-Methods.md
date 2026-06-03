# Import Methods in dansal

dansal provides multiple ways to import events, each suited to different use cases and data sources.

## 1. iCal Import (`.ics` files)

The most universal import method supporting standard iCalendar format.

### API Endpoint
```
POST /api/v1/events
Content-Type: text/calendar
```

### Supported Fields

| iCal Field | Maps To | Notes |
|------------|---------|-------|
| `UID` | `uid` | Deduplication key |
| `SUMMARY` | `title` | Event title |
| `DESCRIPTION` | `description` | Event details |
| `DTSTART`/`DTEND` | `start_time`/`end_time` | Timestamps |
| `DURATION` | Used to calculate `end_time` | When DTEND absent |
| `LOCATION` | Location name | Creates new location if needed |
| `GEO` | Location coordinates | Latitude/longitude |
| `CATEGORIES` | `tags` | Event categorization |
| `STATUS: CANCELLED` | `is_cancelled` | Cancellation flag |
| `ORGANIZER` | Organization | Finds/creates organization |
| `ATTACH` (image) | Event image | Image attachment |
| `RRULE` | Recurring events | Expanded automatically |

### Example Usage

```bash
curl -X POST \
  -H "Authorization: Bearer your_token" \
  -H "Content-Type: text/calendar" \
  --data-binary @events.ics \
  http://localhost:8000/api/v1/events
```

### Optional Parameters

- `organization_id`: Assign all imported events to specific organization
- `tags`: Add additional tags to all imported events

## 2. Folkdance.json Import

Specialized format for folk dance events with automatic detection.

### API Endpoint
```
POST /api/v1/fetchurl
{
  "url": "https://example.com/folkdance.json",
  "type": "folkdance-json"
}
```

### Features

- Automatic type detection via HEAD request
- Specialized field mapping for folk dance events
- Bulk import with tag inheritance
- Organization assignment

## 3. API JSON Import

Programmatic event creation with full control over all fields.

### Single Event
```json
{
  "uid": "unique-id-123",
  "title": "Bal Folk",
  "description": "Weekly folk dance",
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

### Event Series
```json
{
  "title": "Weekly Dance",
  "has_ball": true,
  "tags": ["bal-folk"],
  "location": { "location": "Kulturzentrum" },
  "date": [
    {
      "description": "Week 1",
      "start_time": "2026-05-15T20:00:00",
      "end_time": "2026-05-15T23:00:00"
    },
    {
      "description": "Week 2",
      "start_time": "2026-05-22T20:00:00",
      "end_time": "2026-05-22T23:00:00"
    }
  ]
}
```

### Bulk Import
```json
[
  {"title": "Event 1", "start_time": "2026-05-15T20:00:00"},
  {"title": "Event 2", "start_time": "2026-05-16T20:00:00"}
]
```

## 4. Fetch Sources (Persistent Feeds)

Store external calendar URLs for scheduled imports.

### Create Single Source
```bash
curl -X POST \
  -H "Authorization: Bearer your_token" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/calendar.ics", "tags": ["bal-folk"], "organization": "My Club"}' \
  http://localhost:8000/api/v1/fetchurl
```

### Bulk Import
```json
{
  "entries": [
    "https://example.com/feed1.ics",
    "https://example.com/feed2.ics",
    "bal-folk"
  ],
  "tags": ["Germany"],
  "organization": "My Dance Club"
}
```

### Management Endpoints

- `GET /api/v1/fetchurl` - List all sources
- `POST /api/v1/fetchurl/{id}/fetch` - Manual re-import
- `POST /api/v1/fetchurl/fetch-all` - Import from all sources

## Import Workflow Recommendations

### For Event Organizers
1. **One-time import**: Use iCal upload for existing events
2. **Recurring events**: Use event series JSON format
3. **Ongoing feeds**: Set up fetch sources for automatic updates

### For Developers
1. **Programmatic access**: Use JSON API for full control
2. **Bulk operations**: Use array format for multiple events
3. **Automation**: Use fetch sources with scheduled imports

### For Migration
1. **Export from old system**: Get iCal or JSON export
2. **Test import**: Try with small batch first
3. **Verify data**: Check imported events before publishing
4. **Set up automation**: Configure fetch sources for ongoing sync

## Troubleshooting

- **Deduplication**: Events with same UID are updated, not duplicated
- **Organization requirements**: Users must be org members to import for that org
- **Permission errors**: Check your role (admin/user/publisher/viewer)
- **Format issues**: Validate your iCal/JSON before import

## Best Practices

1. **Use UIDs**: Always include stable UIDs for reliable updates
2. **Tag consistently**: Use standardized tags for better discovery
3. **Test first**: Try imports with small datasets before full migration
4. **Monitor imports**: Check fetch source status regularly
5. **Backup first**: Always backup before major imports