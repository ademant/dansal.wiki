# dansal compared with other federated event platforms

*Last reviewed: 9 December 2026. Sources are listed at the end of the page.*

[Gancio](https://gancio.org/) and [Mobilizon](https://joinmobilizon.org/) are the two established federated, self-hostable event platforms. [Der Smarte Gemeinschaftskalender](https://github.com/Der-Smarte-Gemeinschaftskalender/der-smarte-gemeinschaftskalender) (DSG) is a German fork of Mobilizon that has been adapted for municipal and public-sector use. Both are general-purpose: any kind of event, any kind of organizer. **dansal is a third option, not a better version of any of them** — it's built specifically for the folk-dance event circuit (balfolk, fest-noz, and similar traditional-dance communities), and that focus shows up less in a feature checklist than in one specific thing: most dance organizers already publish their events somewhere else (a venue's own site, a club's iCal feed, a regional association's calendar) before they'd ever type them into a new platform by hand. dansal is built around importing and merging *those* existing feeds — with deduplication, location matching, and per-source attribution — rather than assuming data entry starts from zero.

Since this page was first written, several newer projects have appeared: [Pavillion](https://pavillion.social/), [EveryCal](https://github.com/burnoutberni/everycal) and [Constellate](https://github.com/burnoutberni/constellate) are standalone platforms and are compared [below](#newer-projects). [ActivityPub Events for Statamic](#adjacent-tools-activitypub-events-for-statamic) is an add-on for an existing CMS rather than a platform of its own.

## When to pick which

- **Gancio** — simplest to self-host, general-purpose, good fit for a single local community's own events typed in by hand.
- **Mobilizon** — the most full-featured for *organizing* (groups, discussions, member management) beyond just listing events; general-purpose, not dance-specific.
- **Der Smarte Gemeinschaftskalender (DSG)** — a German fork of Mobilizon with a focus on municipalities, public institutions, and community calendars. Best fit for German-speaking public sector use cases that want Mobilizon's federation and group features, but with adaptations for that context.
- **Pavillion** — calendars for local communities (organizers, cities, tourism boards) that follow and repost each other; ICS import and multilingual content. Free, with an optional paid plan per calendar for extras such as embedding.
- **EveryCal** — a self-hosted event server for individuals and venues, with RSVPs that federate, venue scrapers, and JSON/iCal feeds per account.
- **Constellate** — a social, multi-instance event network (mentions, trending, recommendations, nearby search); currently a public alpha.
- **dansal** — best fit when you're aggregating a region's worth of *existing* dance-event calendars (clubs, venues, associations) rather than starting from a blank page, and when the events themselves have dance-specific structure worth modeling (multi-room festival timetables, musicians/instructors, dance-style tags, workshop difficulty).

None of these claims to do everything the others do — picking one over another is a question of what kind of organizing you're actually doing.

## Comparison

| Area | dansal | Gancio | Mobilizon | Der Smarte Gemeinschaftskalender (DSG) |
|---|---|---|---|---|
| Focus | Folk-dance events specifically (tag vocabulary for format/level/type, dance styles, musicians, instructors) | General-purpose events | General-purpose events + community organizing (groups, discussions) | General-purpose community calendar with a focus on municipalities and the public sector (based on Mobilizon) |
| Tech Stack | Go (API + web), SQLite | Node.js | Elixir/Phoenix, PostgreSQL | PHP, Vue, PostgreSQL (fork of Mobilizon) |
| Feed import | iCal, jCal, RSS, JSON and JSON-LD feeds, plus fediverse accounts, polled on a schedule, with a 5-tier deduplication system (UID → URL → location+time → title+time → fuzzy match) so the same event from multiple feeds doesn't create duplicates | No documented scheduled feed-import/deduplication system as of this writing | Supports iCal import/export alongside Meetup/Eventbrite import tooling — not absent, but without dansal's multi-tier dedup against re-imports from the same source | Inherits Mobilizon's iCal import/export capabilities. No documented equivalent to dansal's multi-tier, scheduled feed aggregation and deduplication system as of this writing |
| Venues | Parent/child locations (a festival venue's individual rooms inherit the building's address/coordinates), plus alias tracking so a feed's venue name auto-matches an existing location after the first manual mapping | Basic location field | Basic location field | Basic location field (inherited from Mobilizon) |
| ActivityPub | Organizations, the instance (relay) and tags are followable actors; events are objects, not actors. Events go out as `Note`s by default, and as FEP-8a8e `Event`s to servers the admin lists (e.g. Mobilizon). Incoming `Event`s are stored, and accounts can be followed as import sources | Events are followable actors; federates with Mobilizon | Events and groups are followable actors | Events and groups are followable actors (inherited from Mobilizon) |
| Admin tooling | CLI (`dansal_admin`) and a separate web admin UI, both talking to the same API | Web UI | Web UI | Web UI (adapted from Mobilizon) |
| Deployment | 4 systemd services (API, web, admin UI, docs) behind one reverse proxy, two SQLite databases, no external DB server | Single service | Single service (Elixir/Phoenix) | Docker-based deployment (as documented in the repository), typically with PostgreSQL |

Where these tables say "no documented X" for a project, that reflects what's published about it at the time of writing, not a claim about its source code — worth checking directly if it matters for your decision.

## Newer projects

These three are younger and changing fast. The table records what their own documentation says. **Unknown** means the documentation doesn't say, not that the feature is missing.

| Area | Pavillion | EveryCal | Constellate |
|---|---|---|---|
| Focus | Community calendars for organizers, curators (cities, chambers of commerce, tourism boards) and community champions | Your own event server: rich event pages, following local and remote accounts, venue imports | Federated event network with social features (mentions, trending, recommendations, nearby search) |
| Tech stack | Node.js/Express, PostgreSQL (SQLite in development) | Node.js (Hono, React/Vike), SQLite | TypeScript/Node.js, PostgreSQL (Prisma) |
| Licence | MPL-2.0 | AGPL-3.0-only | AGPL-3.0 |
| Maturity | Onboarding early communities; no tagged releases | No tagged releases; the project describes its federation as complete for event create/update/delete | "Public Alpha"; no tagged releases |
| Event federation | Calendars follow, share and repost each other's events over ActivityPub. Object types and activities aren't documented on the pages reviewed | `Event` objects with Create/Update/Delete/Announce; RSVPs federate (`Accept`/`Join`, `TentativeAccept`, `Reject`/`Leave`); delivery retries with backoff | Create, Update, Delete, Follow, Accept, Reject, Like, Announce, TentativeAccept, Undo; claims compatibility with Mastodon and Mobilizon |
| API | Unknown | REST endpoints under `/api/v1` (incl. feeds), no published spec | REST endpoints listed in the README, no published spec |
| Imports / feeds | ICS import (Google Calendar, CivicPlus, WordPress named); scheduled imports announced as a paid feature; export in standard formats | iCal import and export, JSON and `.ics` feeds per account, private token feed, scheduled venue scrapers | iCal export, Google Calendar integration; import unknown |
| Attendance | Unknown (accessibility details per event and venue) | RSVP (going / maybe / not going), federated | RSVP reminders; registration and tickets unknown |
| Deployment | Docker Compose (app, worker, PostgreSQL) | Docker, one process for API and pages | Docker with Caddy and PostgreSQL |

## Adjacent tools: ActivityPub Events for Statamic

[ActivityPub Events for Statamic](https://github.com/ethernick/statamic-activitypub-events) isn't a platform. It's an add-on for sites built with the [Statamic](https://statamic.com/) CMS (PHP, flat files) that already use its companion ActivityPub add-ons. It publishes a site's events as ActivityStreams `Event` objects, with a `Note` fallback for Mastodon, ticket links (FEP-0ea0, schema.org `Offer`) and an `Announce` to Mobilizon. Imports, feeds and an API aren't documented.

- **Status:** pre-release, version 0.1.0, not yet on the Statamic Marketplace.
- **Licensing:** source-available under the Statamic Commercial License: free for local development and testing, while live production use needs a commercial licence. The add-on's README doesn't say whether Statamic itself must be a paid edition.

It suits an organization whose website already runs on Statamic and wants its events in the fediverse, rather than someone choosing a calendar platform.

## dansal's actual differentiators

1. **Built for aggregation, not just hosting.** The feed importer (iCal/RSS/JSON) plus its 5-tier dedup and location-alias matching exist because the realistic way a regional dance calendar gets populated is "import everyone's existing feed," not "ask every venue to use a new tool."
2. **Domain-specific data model.** Musicians, instructors, dance styles, workshop difficulty, and multi-room festival timetables are first-class, not bolted on as free-text fields.
3. **Organizations and tags federate, not just events.** A dance association's page, and each tag (e.g. `#BalFolk`), is a followable ActivityPub actor; events reach followers as posts that Mastodon shows directly, or as `Event` objects for event platforms.
4. **Split admin surface.** A CLI for scripting/automation and a web UI for day-to-day moderation, both backed by the same API — useful for an instance run by volunteers with different comfort levels.

## Sources

Reviewed on 9 December 2026: [pavillion.social](https://pavillion.social/), [docs.pavillion.social](https://docs.pavillion.social/), [Pavillion repository](https://github.com/stephenhoward/pavillion); [EveryCal README](https://github.com/burnoutberni/everycal); [Constellate README](https://github.com/burnoutberni/constellate); [ActivityPub Events for Statamic README](https://github.com/ethernick/statamic-activitypub-events). The Gancio, Mobilizon and DSG columns are from the previous revision of this page (October 2026). dansal's federation is described in detail in [FEDERATION.md](https://github.com/ademant/dansal/blob/main/FEDERATION.md).

## See Also
- [Architektur](Architektur) – Technical architecture overview
- [Datenstruktur](Datenstruktur) – Data model details
- [Veranstaltungsimport](Veranstaltungsimport) – Import methods
- [Veranstaltungsexport](Veranstaltungsexport) – Export methods
