# Platform Comparison: dansal vs. Other Fediverse Event Platforms

This page compares **dansal** with other Fediverse/ActivityPub event platforms to highlight its unique strengths and differentiators.

---

## Comparison Table

| Feature | dansal | Mobilizon | Gancio | Gath | Eventyay | Friendica/Hubzilla |
|---------|--------|----------|--------|------|---------|-------------------|
| **Domain Specialization** | ✅ **Bal-folk/folk-dance focused** | ❌ General events | ❌ General events | ❌ General events | ❌ FOSS conferences | ❌ General social |
| **Architecture** | ✅ **4 separate services** (API, web, admin, docs) | ❌ Monolithic | ❌ Monolithic | ❌ Monolithic | ❌ Monolithic | ❌ Monolithic |
| **Data Model** | ✅ **Rich: Events + Musicians + Instructors + Organizations + Venues + Tags** | ⚠️ Basic event data | ⚠️ Basic event data | ❌ Minimal | ⚠️ Conference-focused | ❌ Social-first |
| **Database Design** | ✅ **Dual SQLite** (calendar.db + web.db) | ❌ Single DB | ❌ Single DB | ❌ Single DB | ❌ Single DB | ❌ Single DB |
| **Import/Export** | ✅ **iCal, JSON, RSS (import & export)** | ⚠️ iCal export only | ⚠️ Limited | ❌ None | ❌ None | ❌ None |
| **Deduplication** | ✅ **5-tier system** (UID, URL, location+time, title+time, fuzzy) | ❌ Basic | ❌ Basic | ❌ None | ❌ None | ❌ None |
| **Location Management** | ✅ **Aliases + parent-child rooms + geocoding cache** | ❌ Basic | ❌ Basic | ❌ None | ❌ None | ❌ None |
| **ActivityPub** | ✅ **Events + Organizations** | ✅ Events only | ✅ Events only | ✅ Events only | ❌ None | ✅ Events |
| **Languages** | ✅ **12 languages** (br, ca, cs, de, en, es, fr, it, nl, pl, pt, uk) | ⚠️ ~10 languages | ❌ 2-3 languages | ❌ 1-2 languages | ❌ English | ⚠️ Various |
| **Admin Interface** | ✅ **CLI + Web UI** | ❌ Web only | ❌ Web only | ❌ CLI only | ❌ Web only | ❌ Web only |
| **Tag System** | ✅ **Flexible tags** (replaces has_ball, has_workshop booleans) | ❌ Boolean fields | ❌ Boolean fields | ❌ None | ❌ Boolean fields | ❌ None |
| **Series/Templates** | ✅ **Event series + templates** | ❌ None | ❌ None | ❌ None | ⚠️ Conference series | ❌ None |
| **Runtime Config** | ✅ **No restart** (site_settings table) | ❌ Restart needed | ❌ Restart needed | ❌ Restart needed | ❌ Restart needed | ❌ Restart needed |

---

## dansal's Unique Selling Points (USPs)

### 1. Vertical Domain Expertise
- **Only platform specifically designed for bal-folk/folk-dance events**
- Pre-built understanding of: venues with multiple rooms, dance workshops, festivals, musicians, instructors, organizations
- **Tag-based categorization** instead of rigid boolean fields (e.g., `bal-folk`, `fest-noz`, `workshop`, `dance-workshop`, `music-course`)

### 2. Advanced Architecture
- **Four independent services** built from a single monorepo:
  - **dansal**: REST API + core logic + calendar.db
  - **dansal-web**: Web frontend + ActivityPub + web.db
  - **dansal-webmin**: Admin web UI
  - **dansal-doc**: Documentation server
- **Dual database design**: Separates content (calendar.db) from presentation/ActivityPub state (web.db)

### 3. Sophisticated Data Management
- **5-tier deduplication** prevents duplicate events from multiple feeds:
  1. Exact UID match
  2. Exact URL match
  3. Location + start_time ±3h
  4. Title + start_time ±3h
  5. Fuzzy title + source + start_time ±3h (flags for admin review)
- **Location aliasing**: Feed locations auto-match to DB locations after first manual mapping
- **Parent-child locations**: Rooms inherit address/coordinates/parking from parent buildings
- **Geocoding cache**: Reduces external API calls

### 4. Flexible Import/Export
- **Supports iCal, JSON, RSS** for both import and export
- **Regular feed imports** with automatic deduplication
- **Single iCal link imports** for one-off events
- **WordPress plugin integration** via REST API
- **Template-based event creation** for recurring events

### 5. Multi-Interface Administration
- **CLI (`dansal_admin`)** for power users and scripting
- **Web admin UI (`dansal-webmin`)** for browser-based management
- **Privileged Unix socket** for admin operations (no network exposure)

### 6. Self-Hosted Focus
- **No SaaS**: Full control over data and deployment
- **Systemd integration**: Proper service management with template units
- **SQLite databases**: No external DB server required, easy backups

### 7. Internationalization
- **12 built-in languages**: Basque (br), Catalan (ca), Czech (cs), German (de), English (en), Spanish (es), French (fr), Italian (it), Dutch (nl), Polish (pl), Portuguese (pt), Ukrainian (uk)

---

## Summary: Why dansal Stands Out

| Category | Unique Selling Point |
|----------|----------------------|
| **Niche** | Only folk-dance specialized platform with domain-specific data model |
| **Architecture** | Most modular architecture (4 services + dual database) |
| **Data Model** | Richest event-related data structure (musicians, instructors, venues, tags) |
| **Import** | Most advanced deduplication and auto-matching system |
| **Admin** | Only platform with both CLI + Web admin UI |
| **Deployment** | Pure self-hosted with systemd integration and no external dependencies |
| **Languages** | 12 built-in languages out of the box |

---

**dansal is the best choice if you need a self-hosted, folk-dance specialized platform with advanced import capabilities, a clean separation between content and presentation, and comprehensive administration tools.**

---

## See Also
- [Architektur](Architektur) – Technical architecture overview
- [Datenstruktur](Datenstruktur) – Data model details
- [Veranstaltungsimport](Veranstaltungsimport) – Import methods
- [Veranstaltungsexport](Veranstaltungsexport) – Export methods
