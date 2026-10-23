# Comparison: dansal vs. kalender.digital, Google Calendar & plug.events

This comparison looks at calendar/event tools beyond ActivityPub services. It's focused on practical features for event calendars.

## Quick verdict
- **Google Calendar** – Ubiquitous, simple personal/team calendar. Great for individuals, weak for public community discovery and aggregation.
- **kalender.digital** – Strong for private/shared team calendars with booking, link-based access, reminders. SaaS, closed source.
- **plug.events** – Community/event discovery platform focused on events (often nightlife/culture). More of a directory than a self-hostable calendar you fully control.
- **dansal** – Best for public, community-driven event discovery with feed aggregation, domain-specific folk-dance model, federation, and self-hosting.

## Feature comparison

| Area | dansal | kalender.digital | Google Calendar | plug.events |
|---|---|---|---|---|
| **Model** | Public event calendar / community discovery | Private/team calendar (scheduling-focused) | Personal/team calendar (scheduling-focused) | Public event discovery platform / directory |
| **Hosting** | Self-hosted (MIT) | SaaS only (closed source) | SaaS only (Google) | SaaS only (closed source) |
| **Free tier** | Fully free, all features available | Free tier (limited) | Free for personal use | Mostly free to browse; event publishing varies |
| **Account required** | Not for browsing. Accounts for editing/publishing | Not strictly required to view via access links | Required for creating/managing calendars | Often required to create/publish events |
| **Public discovery** | Excellent (map, city pages, tags, search, embeds) | Limited (only if you share a public link) | Very limited (not built for public discovery) | Good (event directory/discovery) |
| **Sharing** | Public pages, embeddable widgets, ActivityPub, shareable URLs | Link-based access (no login), per-link permissions, password, custom slugs | Share calendars by email/groups; limited public sharing | Share event links, social sharing |
| **Permissions** | Role-based (admin/publisher/user) + org membership | Per access link + per sub-calendar matrix | Google account permissions (very coarse for public) | Publisher permissions vary |
| **Sub-calendars / categories** | Tags, dances, organisations, series, locations/rooms | "Unterkalender" | Multiple calendars | Categories/tags |
| **Import** | iCal, RSS, JSON, folkdance-json, gancio-json, jCal, JSON-LD, Kufer | iCal URL or .ics upload | iCal URL import (subscribe) | Unclear / limited |
| **Export** | iCal/RSS/JSON with `?days=` and `?count=` windows, per-event .ics and webcal subscriptions, admin CSV export of events, timetable CSV/JSON | iCal feed per sub-calendar, .ics download, Excel (Premium), PDF/print | iCal export/subscribe | Varies |
| **Recurrence** | RRULE with expansion, event series | Series/recurring events | Strong recurring events | Varies by event |
| **Booking / RSVP** | Event RSVP with capacity, approval, QR check-in | Slot-based booking (products), RSVP/Anmeldungen | Google Calendar appointment slots (limited), no built-in public RSVP for arbitrary events | Often has RSVP/ticketing links or integrations |
| **Notifications / reminders** | Email/Telegram/Matrix for account users | Email + SMS reminders, change notifications, agenda digest, unsubscribe | Email/app notifications, reminders | Varies |
| **Calendar views** | Map, week grid, list grouped by day, mini-calendar, city pages, festival index | Tag/week/month/year/list/planer views, drag & drop | Day/week/month/year/agenda views | List/grid/directory views |
| **Mobile / apps** | Responsive web, installable PWA with an offline watchlist, iCal feeds for native calendars | Responsive web + native Android/iOS/macOS apps | Excellent native apps (Android/iOS) | Mobile web/app varies |
| **Embeds** | Rich embed widgets (/embed/*) with filtering | Website embedding via embed code | Very limited embeds | Limited |
| **API / webhooks** | REST API, API keys, publisher webhooks with HMAC | API (Premium) | Google Calendar API (extensive but locked into Google ecosystem) | Unclear / not a major selling point |
| **Federation** | ActivityPub (org/tag actors), OpenActive | None | None | None |
| **Privacy / data** | Self-hosted = full data control, no tracking by default | SaaS in Germany, GDPR-focused, IP anonymisation | Google ecosystem, extensive data collection | SaaS, closed source |
| **Extensibility** | WordPress plugin, CLI, webhooks, full source | WordPress plugin, limited | Extensive ecosystem but vendor lock-in | Limited |

## When to choose which
- **Choose Google Calendar** if you need personal/team scheduling with great apps and calendar sync.
- **Choose kalender.digital** if you need private/shared team calendars with booking, link-based access, and a polished SaaS experience.
- **Choose plug.events** if you want a public event directory to list/find events in a certain region/culture without self-hosting.
- **Choose dansal** if you need public community discovery, feed aggregation, domain-specific event data, federation, and full control/self-hosting.

## Notes
Features may change over time. plug.events info is based on general public perception as details are not always obvious from docs.
