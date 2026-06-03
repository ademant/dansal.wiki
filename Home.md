# dansal Wiki

Welcome to the dansal wiki! dansal is a comprehensive calendar and event management system with powerful import capabilities.

## Import Capabilities

dansal supports multiple import methods to get your events into the system:

### 1. iCal Import
- Standard `.ics` file upload via API
- Automatic field mapping (SUMMARY → title, DTSTART → start_time, etc.)
- RRULE support for recurring events
- Organizer detection and organization creation
- Image attachment handling

### 2. Folkdance.json Import
- Specialized format for folk dance events
- Automatic type detection via HEAD request
- Tag and organization assignment
- Bulk import capability

### 3. API-Based Import
- JSON single event creation
- JSON event series (shared title/location, multiple dates)
- Bulk JSON array upload
- Automatic deduplication via UID

### 4. Fetch Sources
- Persistent external calendar feeds
- Scheduled automatic imports
- Type auto-detection (ical/folkdance-json)
- Organization and tag assignment
- Manual trigger capability

## Quick Start

1. **Set up your organization**: Create or import your organization profile
2. **Import events**: Use one of the import methods above
3. **Configure notifications**: Set up email, Telegram, or Matrix alerts
4. **Publish events**: Make events visible to the public

## Key Features

- Multi-channel notifications (email, Telegram, Matrix)
- Role-based access control (admin, user, publisher, viewer)
- Geospatial event discovery
- ActivityPub federation support
- Comprehensive admin CLI tools
- Multi-language interface (8 languages)

## Getting Help

- Check the [API Documentation](API.md) for technical details
- Use `dansal_admin help` for CLI commands
- Review the [admin documentation](dansal_admin.md) for setup instructions