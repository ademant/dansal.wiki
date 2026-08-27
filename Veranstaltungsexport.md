Genauso wie Veranstaltungen importiert werden können (siehe [Veranstaltungsimport](Veranstaltungsimport)), lassen sie sich auch wieder exportieren – für den eigenen Kalender, für Follower im Fediverse, oder eingebettet auf einer fremden Webseite. Alle drei Wege sind unabhängig voneinander und lassen sich beliebig kombinieren.

* **iCal-/RSS-/JSON-Export** – klassische Abo-Links für Kalender-Apps und Feed-Reader
* **ActivityPub** – Veranstaltungen und Organisationen im Fediverse abonnieren (z. B. über Mastodon)
* **Einbettung** – fertige Widgets zum Einbinden auf der eigenen Webseite per iFrame

![](dansal_overview_export.jpg)

## iCal-/RSS-/JSON-Export

Jede Veranstaltungsübersicht lässt sich als klassischer Abo-Link abrufen, den ein Kalenderprogramm oder Feed-Reader regelmäßig selbst neu einliest. Unterstützt werden drei Formate über die Dateiendung:

| Endung | Format | Typischer Einsatzzweck |
|---|---|---|
| `.ics` | iCal | Abo in Kalender-Apps (Kalender-App, Thunderbird, Google Kalender …) |
| `.rss` | RSS | klassische Feed-Reader |
| `.json` | JSON | eigene Auswertung/Integration |

**Verfügbare Übersichten:**
* `/feed/events.<format>` – alle künftigen, veröffentlichten Veranstaltungen der Instanz
* `/feed/org/<slug>/events.<format>` – nur Veranstaltungen einer Organisation
* `/feed/musician/<slug>/events.<format>` – nur Veranstaltungen mit einem bestimmten Musiker
* `/feed/instructor/<id>/events.<format>` – nur Veranstaltungen mit einem bestimmten Anleiter
* `/feed/location/<slug>/events.<format>` – nur Veranstaltungen an einem bestimmten Ort
* `/events/<id>.ics` – eine einzelne Veranstaltung, z. B. zum direkten Eintragen in den eigenen Kalender

Diese Links finden sich als Verweis auf den jeweiligen Seiten (Organisation, Musiker, Anleiter, Ort). Da sie öffentlich und ohne Anmeldung abrufbar sind, kann sie z. B. auch eine andere Balfolk-Plattform als Quelle für ihren eigenen [Import](Veranstaltungsimport) verwenden.

### Tag-Feeds (Atom/JSON Feed)

Zusätzlich lässt sich jedes Tag (z. B. „Fest Noz" oder „Festival", siehe [Datenstruktur](Datenstruktur#veranstaltung)) auch als klassischer Feed abonnieren, unabhängig von Organisation oder Ort:

* `/tags/<slug>.atom` – Atom-Feed
* `/tags/<slug>.jsonfeed` – [JSON Feed](https://www.jsonfeed.org/)

Damit lässt sich z. B. „alle Fest-Noz-Termine der Region" in einem Feed-Reader abonnieren, ohne sich auf eine einzelne Organisation festzulegen.

## Fediverse (ActivityPub)

Neben klassischen Feeds veröffentlicht dansal Veranstaltungen auch aktiv im [Fediverse](https://de.wikipedia.org/wiki/Fediverse) über das ActivityPub-Protokoll – demselben Protokoll, über das z. B. Mastodon-Accounts kommunizieren. Ein Vorteil gegenüber einem Feed-Abo: Änderungen und Absagen an einer bereits angekündigten Veranstaltung werden aktiv an alle Follower zugestellt, statt dass diese selbst regelmäßig nachsehen müssen.

**Was lässt sich abonnieren?**
* **Jede Organisation** hat einen eigenen Fediverse-Account, erreichbar über `@<slug>@<instanz-domain>` – genau wie ein Mastodon-Account kann er in Mastodon & Co. gesucht und gefolgt werden
* **Jedes Tag** hat ebenfalls einen eigenen, folgbaren Account (`@<tag-slug>@<instanz-domain>`), z. B. um allen Ball-Terminen der Instanz zu folgen, unabhängig vom Veranstalter

**Was wird veröffentlicht?** Für jede veröffentlichte Veranstaltung wird eine Nachricht (technisch: eine „Note"-Aktivität) an alle Follower des jeweiligen Organisations- und Tag-Accounts zugestellt:
* eine neue Veranstaltung → eine neue Nachricht
* eine inhaltliche Änderung (z. B. neuer Programmpunkt) → eine aktualisierte Nachricht
* eine Absage oder Löschung → die Nachricht wird als gelöscht markiert

Die Organisationsseite selbst (`/org/<slug>`) ist gleichzeitig die Profilseite des Accounts – Beschreibung, Profil- und Bannerbild sowie Kontaktangaben aus der [Organisation](Datenstruktur#organisation) werden direkt als Fediverse-Profil ausgeliefert.

## Einbettung auf der eigenen Webseite

Wer keine eigene Terminverwaltung betreiben möchte, kann fertige Widgets von dansal per `<iframe>` in die eigene Webseite einbetten. Damit lassen sich z. B. eine Karte, eine Terminliste oder eine einzelne Veranstaltung direkt auf der Vereinsseite anzeigen, ohne die Inhalte doppelt pflegen zu müssen.

| Widget | Adresse | Beschreibung |
|---|---|---|
| Terminliste | `/embed/events` | filterbare Liste kommender Veranstaltungen |
| Einzelne Veranstaltung | `/embed/event/<id>` | Karte zu genau einer Veranstaltung |
| Organisationsprofil | `/embed/org/<slug>` | Profilkarte mit den nächsten Terminen |
| Nächste Termine | `/embed/next` | minimalistisches Terminticker |
| Karte der Orte | `/embed/locations` | Karte aller Orte mit Terminanzahl |
| Kombi-Kalender | `/embed/calendar` | Karte + Terminliste mit Datumsbereich und Tag-Filter |

Alle Widgets lassen sich per Adresszeile filtern, z. B. auf eine Organisation (`?org=<slug>`, mehrfach angebbar), einen Ort (`?location=<id>`) oder eine Sprache (`?lang=de`). Eine vollständige, maschinenlesbare Liste aller Widgets und ihrer Parameter steht unter `/embed/manifest.json` – praktisch für Entwickler, die eine eigene Integration bauen (z. B. das WordPress-Plugin **wp-dansal**, das genau darüber seine Einstellungsseite aufbaut).

**Beispiel** – die nächsten fünf Termine einer Organisation einbetten:

```html
<iframe
  src="https://<instanz-domain>/embed/next?org=<slug>&count=5"
  style="width:100%; border:0; height:400px" loading="lazy">
</iframe>
```

Die Anzeigesprache lässt sich per `lang`-Parameter fest vorgeben; ohne diesen Parameter wird sie wie auf der übrigen Plattform aus Cookie bzw. Browsereinstellung des Besuchers ermittelt. Die Widgets sind, wie die restliche Plattform, für mobile Bildschirme optimiert.
