# Database Design Recommendations for Dansal

The current data model in [[dansal](https://github.com/ademant/dansal?utm_source=chatgpt.com)](https://github.com/ademant/dansal?utm_source=chatgpt.com) is a solid foundation:

* **Event** → happens at one location
* **Location** → can host many events
* **Organization** → can organize many events at different locations

This structure works well, but several improvements can make the schema more flexible and scalable.

---

## Recommended Data Model

### `organizations`

Stores groups that organize events.

```sql
CREATE TABLE organizations (
    id UUID PRIMARY KEY,
    name TEXT NOT NULL,
    slug TEXT UNIQUE NOT NULL,
    website TEXT,
    email TEXT,
    description TEXT,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL
);
```

### `locations`

Stores reusable venues.

```sql
CREATE TABLE locations (
    id UUID PRIMARY KEY,
    name TEXT NOT NULL,
    address TEXT,
    postal_code TEXT,
    city TEXT NOT NULL,
    country TEXT NOT NULL,
    latitude DECIMAL(9,6),
    longitude DECIMAL(9,6),
    website TEXT,
    timezone TEXT,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL
);
```

### `events`

Stores each individual event.

```sql
CREATE TABLE events (
    id UUID PRIMARY KEY,
    organization_id UUID REFERENCES organizations(id),
    location_id UUID NOT NULL REFERENCES locations(id),
    title TEXT NOT NULL,
    slug TEXT UNIQUE NOT NULL,
    description TEXT,
    start_at TIMESTAMP NOT NULL,
    end_at TIMESTAMP,
    status TEXT NOT NULL DEFAULT 'draft',
    event_type TEXT,
    source_url TEXT,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL
);
```

---

## Recommended Improvements

## 1. Support Multiple Organizers

Some events are organized by several organizations.

### `event_organizations`

```sql
CREATE TABLE event_organizations (
    event_id UUID REFERENCES events(id) ON DELETE CASCADE,
    organization_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
    role TEXT,
    PRIMARY KEY (event_id, organization_id)
);
```

### Benefits

* Supports co-organized events
* Tracks organizer roles (host, partner, sponsor)
* More flexible than a single `organization_id`

---

## 2. Normalize Event Types

### `event_types`

```sql
CREATE TABLE event_types (
    id UUID PRIMARY KEY,
    name TEXT NOT NULL,
    slug TEXT UNIQUE NOT NULL,
    icon TEXT
);
```

Add `event_type_id` to `events`.

### Benefits

* Consistent categorization
* Easier filtering
* UI metadata support

---

## 3. Support Recurring Events

### `event_series`

```sql
CREATE TABLE event_series (
    id UUID PRIMARY KEY,
    organization_id UUID REFERENCES organizations(id),
    title TEXT NOT NULL,
    recurrence_rule TEXT NOT NULL,
    default_location_id UUID REFERENCES locations(id)
);
```

Add `event_series_id` to `events`.

### Benefits

* Models monthly or weekly dances
* Simplifies event generation

---

## 4. Support Artists and Bands

### `artists`

```sql
CREATE TABLE artists (
    id UUID PRIMARY KEY,
    name TEXT NOT NULL,
    website TEXT
);
```

### `event_artists`

```sql
CREATE TABLE event_artists (
    event_id UUID REFERENCES events(id) ON DELETE CASCADE,
    artist_id UUID REFERENCES artists(id) ON DELETE CASCADE,
    role TEXT,
    PRIMARY KEY (event_id, artist_id)
);
```

---

## 5. Support Tags

### `tags`

```sql
CREATE TABLE tags (
    id UUID PRIMARY KEY,
    name TEXT NOT NULL,
    slug TEXT UNIQUE NOT NULL
);
```

### `event_tags`

```sql
CREATE TABLE event_tags (
    event_id UUID REFERENCES events(id) ON DELETE CASCADE,
    tag_id UUID REFERENCES tags(id) ON DELETE CASCADE,
    PRIMARY KEY (event_id, tag_id)
);
```

Examples:

* beginner-friendly
* live-music
* family-friendly
* outdoor

---

## 6. Add Audit Fields and Soft Delete

Recommended additional columns:

```sql
deleted_at TIMESTAMP NULL,
created_by UUID,
updated_by UUID
```

### Benefits

* Restore deleted data
* Track who made changes

---

## 7. Geospatial Optimization

For map-based searches:

* Store latitude and longitude
* Create indexes on coordinates
* Consider PostGIS if migrating to PostgreSQL

---

## 8. SEO-Friendly Slugs

Add `slug` columns to:

* organizations
* locations
* events

Example URLs:

* `/events/spring-balfolk-berlin`
* `/organizations/tanzhaus-berlin`

---

## 9. Event Status Workflow

Recommended values:

* `draft`
* `published`
* `cancelled`
* `postponed`
* `archived`

---

## 10. Source Tracking for Imports

Useful when importing events from other calendars.

```sql
source TEXT,
source_id TEXT,
source_url TEXT,
last_synced_at TIMESTAMP
```

### Benefits

* Prevent duplicates
* Update existing records
* Track synchronization status

---

## Entity Relationship Overview

```text
organizations ───< event_organizations >─── events ─── locations
                                         │
                                         ├── event_types
                                         ├── event_series
                                         ├── event_tags >── tags
                                         └── event_artists >── artists
```

---

## Minimal Recommended Schema

If you want a practical and maintainable starting point, prioritize:

1. `organizations`
2. `locations`
3. `events`
4. `event_organizations`
5. `event_types`
6. `tags`

---

## Example REST API Endpoints

```http
GET /events
GET /events/{id}
GET /organizations/{id}/events
GET /locations/{id}/events
GET /events?near=52.52,13.40&radius=100km
```

---

## Bottom Line

The current model is correct:

* One event occurs at one location.
* One organization can organize many events.

The most valuable enhancements are:

* Many-to-many event/organization support
* Normalized event types
* Tags
* Recurring events
* Source tracking
* Geospatial indexing

These improvements will make the platform much more scalable and suitable for an international balfolk event calendar.