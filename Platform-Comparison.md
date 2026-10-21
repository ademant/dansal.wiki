# dansal vs. Gancio vs. Mobilizon vs. Der Smarte Gemeinschaftskalender

[Gancio](https://gancio.org/) and [Mobilizon](https://joinmobilizon.org/) are the two established federated, self-hostable event platforms. [Der Smarte Gemeinschaftskalender](https://github.com/Der-Smarte-Gemeinschaftskalender/der-smarte-gemeinschaftskalender) (DSG) is a German fork of Mobilizon that has been adapted for municipal and public-sector use. Both are general-purpose: any kind of event, any kind of organizer. **dansal is a third option, not a better version of any of them** — it's built specifically for the folk-dance event circuit (balfolk, fest-noz, and similar traditional-dance communities), and that focus shows up less in a feature checklist than in one specific thing: most dance organizers already publish their events somewhere else (a venue's own site, a club's iCal feed, a regional association's calendar) before they'd ever type them into a new platform by hand. dansal is built around importing and merging *those* existing feeds — with deduplication, location matching, and per-source attribution — rather than assuming data entry starts from zero.

## When to pick which

- **Gancio** — simplest to self-host, general-purpose, good fit for a single local community's own events typed in by hand.
- **Mobilizon** — the most full-featured for *organizing* (groups, discussions, member management) beyond just listing events; general-purpose, not dance-specific.
- **Der Smarte Gemeinschaftskalender (DSG)** — a German fork of Mobilizon with a focus on municipalities, public institutions, and community calendars. Best fit for German-speaking public sector use cases that want Mobilizon's federation and group features, but with adaptations for that context.
- **dansal** — best fit when you're aggregating a region's worth of *existing* dance-event calendars (clubs, venues, associations) rather than starting from a blank page, and when the events themselves have dance-specific structure worth modeling (multi-room festival timetables, musicians/instructors, dance-style tags, workshop difficulty).

None of these claims "does everything the other two do" — picking one over another is a question of what kind of organizing you're actually doing.

## Comparison

| Area | dansal | Gancio | Mobilizon | Der Smarte Gemeinschaftskalender (DSG) |
|---|---|---|---|---|
| Focus | Folk-dance events specifically (tag vocabulary for format/level/type, dance styles, musicians, instructors) | General-purpose events | General-purpose events + community organizing (groups, discussions) | General-purpose community calendar with a focus on municipalities and the public sector (based on Mobilizon) |
| Tech Stack | Go (API + web), SQLite | Node.js | Elixir/Phoenix, PostgreSQL | PHP, Vue, PostgreSQL (fork of Mobilizon) |
| Feed import | iCal, RSS, and JSON feeds, polled on a schedule, with a 5-tier deduplication system (UID → URL → location+time → title+time → fuzzy match) so the same event from multiple feeds doesn't create duplicates | No documented scheduled feed-import/deduplication system as of this writing | Supports iCal import/export alongside Meetup/Eventbrite import tooling — not absent, but without dansal's multi-tier dedup against re-imports from the same source | Inherits Mobilizon's iCal import/export capabilities. No documented equivalent to dansal's multi-tier, scheduled feed aggregation and deduplication system as of this writing |
| Venues | Parent/child locations (a festival venue's individual rooms inherit the building's address/coordinates), plus alias tracking so a feed's venue name auto-matches an existing location after the first manual mapping | Basic location field | Basic location field | Basic location field (inherited from Mobilizon) |
| ActivityPub | Events *and* organizations are independently followable actors | Events are followable actors; federates with Mobilizon | Events and groups are followable actors | Events and groups are followable actors (inherited from Mobilizon) |
| Admin tooling | CLI (`dansal_admin`) and a separate web admin UI, both talking to the same API | Web UI | Web UI | Web UI (adapted from Mobilizon) |
| Deployment | 4 systemd services (API, web, admin UI, docs) behind one reverse proxy, two SQLite databases, no external DB server | Single service | Single service (Elixir/Phoenix) | Docker-based deployment (as documented in the repository), typically with PostgreSQL |

Where this table says "no documented X" for a project, that reflects what's published about it at the time of writing, not a claim about its source code — worth checking directly if it matters for your decision.

## dansal's actual differentiators

1. **Built for aggregation, not just hosting.** The feed importer (iCal/RSS/JSON) plus its 5-tier dedup and location-alias matching exist because the realistic way a regional dance calendar gets populated is "import everyone's existing feed," not "ask every venue to use a new tool."
2. **Domain-specific data model.** Musicians, instructors, dance styles, workshop difficulty, and multi-room festival timetables are first-class, not bolted on as free-text fields.
3. **Organizations federate too, not just events.** A dance association's page is itself a followable ActivityPub actor, separate from any single event.
4. **Split admin surface.** A CLI for scripting/automation and a web UI for day-to-day moderation, both backed by the same API — useful for an instance run by volunteers with different comfort levels.

## See Also
- [Architektur](Architektur) – Technical architecture overview
- [Datenstruktur](Datenstruktur) – Data model details
- [Veranstaltungsimport](Veranstaltungsimport) – Import methods
- [Veranstaltungsexport](Veranstaltungsexport) – Export methods
