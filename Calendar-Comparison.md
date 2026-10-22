# Comparison: dansal vs. kalender.digital

[Kalender.digital](https://kalender.digital/) is a German commercial SaaS calendar service aimed at teams, clubs, families, and organisations. Unlike ActivityPub platforms, it's a closed-source, paid calendar tool. This comparison looks at it purely as a calendar/productivity alternative.

## Quick verdict
- **kalender.digital** is best for simple group/team scheduling with link-based sharing, booking, reminders, and a polished SaaS experience.
- **dansal** is best for community-driven event discovery with feed aggregation, a domain-specific data model for folk dance, ActivityPub federation, and self-hosting/free use.

## Feature comparison

| Area | dansal | kalender.digital |
|---|---|---|
| **Model** | Public event calendar for a community/region (discovery-focused) | Private/team calendar (scheduling-focused) |
| **Hosting** | Self-hosted (MIT), or hosted by others | SaaS only (closed source) |
| **Free tier** | Fully free, all features available | Free tier exists (limited: 6 sub-calendars, 3 access links, 1 booking product, 1-day import interval) |
| **Account required** | Not for browsing/discovery. Accounts needed for editing/publishing | Not strictly required to view via access links; account not required to create a calendar |
| **Sharing** | Public pages by default, embeddable widgets, ActivityPub, shareable URLs | Link-based access (no login), per-link permissions, password protection, custom slugs |
| **Permissions** | Role-based (admin/publisher/user) + org membership | Per access link + per sub-calendar matrix (read/write/add/time-only/hidden details) |
| **Sub-calendars / categories** | Tags, dances, organisations, series, locations/rooms | "Unterkalender" (coloured sub-calendars) |
| **Import** | iCal, RSS, JSON, folkdance-json, gancio-json, jCal, JSON-LD, Kufer | iCal URL or .ics upload (interval limited by plan) |
| **Export** | iCal/RSS/JSON, per-event .ics, timetable CSV/JSON | iCal feed per sub-calendar, .ics download, Excel (Premium), PDF/print |
| **Recurrence** | RRULE with expansion, event series | Series/recurring events |
| **Booking / RSVP** | Event RSVP with capacity, approval, QR check-in | Slot-based booking engine (products with duration/gaps/steps), RSVP/Anmeldungen with participant management |
| **Notifications / reminders** | Email/Telegram/Matrix for account users; no built-in visitor reminders yet (see agenda discussion) | Email + SMS reminders, change notifications by severity, daily/weekly agenda digest, unsubscribe |
| **Calendar views** | Map, week grid, list grouped by day, mini-calendar, city pages, festival index | Tag/week/month/year/list/planer views, drag & drop |
| **Mobile / apps** | Responsive web, iCal feeds for native calendars | Responsive web + native Android/iOS/macOS apps |
| **Embeds** | Rich embed widgets (/embed/*) with filtering | Website embedding via embed code |
| **API / webhooks** | REST API, API keys, publisher webhooks with HMAC | API (Premium), limited |
| **Federation** | ActivityPub (org/tag actors), OpenActive | None |
| **Privacy / data** | Self-hosted = full data control, no tracking by default | SaaS in Germany, GDPR-focused, no sale of data, IP anonymisation |
| **Extensibility** | WordPress plugin, CLI, webhooks, full source | WordPress plugin (documented), limited extensibility |

## When to choose which
- **Choose kalender.digital** if you need a private/shared team calendar with slot booking, SMS reminders, per-link access control, and don't want to self-host.
- **Choose dansal** if you need a public community calendar that aggregates many sources, is federated, domain-specific for folk dance, self-hostable, and free/open source.

## Notes
This is a deliberately pragmatic comparison. Features change over time — check both products' current docs for details.
