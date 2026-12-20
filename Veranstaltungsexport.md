Genauso wie Veranstaltungen importiert werden können (siehe [Veranstaltungsimport](Veranstaltungsimport)), lassen sie sich auch wieder exportieren – für den eigenen Kalender, für Follower im Fediverse, oder eingebettet auf einer fremden Webseite. Alle drei Wege sind unabhängig voneinander und lassen sich beliebig kombinieren.

* **iCal-/RSS-/JSON-Export** – klassische Abo-Links für Kalender-Apps und Feed-Reader
* **ActivityPub** – Veranstaltungen und Organisationen im Fediverse abonnieren (z. B. über Mastodon, Mobilizon, Gancio)
* **Telegram und Matrix** – Ankündigungen in Telegram-Gruppen, ein öffentlicher Matrix-Raum je Veranstaltung
* **Einbettung** – fertige Widgets zum Einbinden auf der eigenen Webseite per iFrame
* **Sammlungen, Bildschirme und Druck** – benannte Veranstaltungsansichten, Vollbildanzeige für Monitore, Poster und druckbare Zeitpläne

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

Die iCal-Dateien tragen neben den Termindaten auch Bild, Farbe, Veranstalter und einen Kalendernamen (RFC 7986), so dass Kalender-Apps sie ansprechend anzeigen. Standardmäßig enthalten sie nur Veranstaltungen, die noch nicht vorbei sind; mit `?past_days=N` kommen die der letzten N Tage dazu. Auf der Veranstaltungsseite gibt es zusätzlich direkte „In Google/Outlook eintragen“-Links.

Diese Links finden sich als Verweis auf den jeweiligen Seiten (Organisation, Musiker, Anleiter, Ort). Da sie öffentlich und ohne Anmeldung abrufbar sind, kann sie z. B. auch eine andere Balfolk-Plattform als Quelle für ihren eigenen [Import](Veranstaltungsimport) verwenden.

### Tag-Feeds (Atom/JSON Feed)

Zusätzlich lässt sich jedes Tag (z. B. „Fest Noz" oder „Festival", siehe [Datenstruktur](Datenstruktur#veranstaltung)) auch als klassischer Feed abonnieren, unabhängig von Organisation oder Ort:

* `/tags/<slug>.atom` – Atom-Feed
* `/tags/<slug>.jsonfeed` – [JSON Feed](https://www.jsonfeed.org/)

Damit lässt sich z. B. „alle Fest-Noz-Termine der Region" in einem Feed-Reader abonnieren, ohne sich auf eine einzelne Organisation festzulegen.

### Merkliste als Kalender

Die Merkliste eines Besuchers liegt zunächst nur im Browser. Wer eine Server-Kopie anlegt, kann dazu einen eigenen **Kalender-Token** erzeugen und die Merkliste unter `/watchlist/feed/<token>.ics` in jeder Kalender-App abonnieren. Der Token ist vom Schlüssel der Merkliste getrennt und jederzeit widerrufbar; gespeichert werden von beiden nur Hashwerte.

## Fediverse (ActivityPub)

Neben klassischen Feeds veröffentlicht dansal Veranstaltungen auch aktiv im [Fediverse](https://de.wikipedia.org/wiki/Fediverse) über das ActivityPub-Protokoll – demselben Protokoll, über das z. B. Mastodon-Accounts kommunizieren. Ein Vorteil gegenüber einem Feed-Abo: Änderungen und Absagen an einer bereits angekündigten Veranstaltung werden aktiv an alle Follower zugestellt, statt dass diese selbst regelmäßig nachsehen müssen.

**Was lässt sich abonnieren?**
* **Jede Organisation** hat einen eigenen Fediverse-Account, erreichbar über `@<slug>@<instanz-domain>` – genau wie ein Mastodon-Account kann er in Mastodon & Co. gesucht und gefolgt werden
* **Jedes Tag** hat ebenfalls einen eigenen, folgbaren Account (`@<tag-slug>@<instanz-domain>`), z. B. um allen Ball-Terminen der Instanz zu folgen, unabhängig vom Veranstalter

**Was wird veröffentlicht?** Jede veröffentlichte Veranstaltung geht einmal auf drei Wegen hinaus:
1. als `Create` vom Account der Organisation an deren Follower (immer),
2. als Boost (`Announce`) vom Relay-Account der Instanz an dessen Follower,
3. als `Create` vom Relay-Account an die Follower jedes Tags der Veranstaltung.

Eine Organisation kann die Wege 2 und 3 abschalten („über das Relay der Instanz und mit Tag-Followern teilen“); ihre eigenen Follower erreicht sie immer.

**Note oder Event – je nach Empfänger.** Mastodon und ähnliche Dienste zeigen eine kurze Nachricht (`Note`) an. Veranstaltungsplattformen wie Mobilizon, Gancio oder Pavillion können dagegen mit einem `Event`-Objekt viel mehr anfangen: Datum, Zeitzone, Ort, Preise und Ticketlink landen dort strukturiert in deren eigenem Kalender. dansal erzeugt deshalb bei jeder Zustellung beide Formen und entscheidet je Empfänger-Server anhand seiner Software (aus dessen NodeInfo, 24 Stunden zwischengespeichert), welche er bekommt; im Zweifel eine `Note`.

**Änderungen nach dem Versand.** Alle fünf Minuten vergleicht dansal-web jede bereits verschickte Veranstaltung mit ihrem aktuellen Stand – unabhängig davon, ob sie über das Formular, die API, einen Feed-Import oder die Absage-Schaltfläche geändert wurde:
* Inhalt geändert (Titel, Zeit, Ort, Beschreibung, Preis, Verfügbarkeit, Absage, Bild) → `Update` an alle bisherigen Empfänger
* nicht mehr veröffentlicht oder gelöscht → `Delete`
* zu einer anderen Organisation verschoben → `Move`, und ein `Create` an die Follower der neuen Organisation
* vorbei → wird nicht mehr beobachtet

Verglichen wird ein Hashwert über den Inhalt der Nachricht, nicht ein Änderungszeitstempel; so wird nichts doppelt verschickt.

**Veranstaltungs-Hashtag und Fotos aus dem Fediverse.** Jede Nachricht trägt neben den Themen-Hashtags einen eigenen Hashtag der Veranstaltung (z. B. `#dansal_4f3a9c21`). Postet ein Account, dem eine Organisation folgt (etwa ein Fotograf auf Pixelfed), ein Foto mit diesem Hashtag, wird es einem Administrator zur Freigabe vorgelegt. Ein freigegebenes Foto wird nur verlinkt, nie heruntergeladen, und nur angezeigt, wenn die Veranstaltung selbst kein Bild hat.

**Reaktionen.** Boosts und Favoriten einer Veranstaltungsnachricht werden gezählt; die Veranstaltungsseite zeigt nur die Anzahl, nie wer reagiert hat.

**Bekannte Server und Sperren.** dansal-web führt ein Verzeichnis aller Fediverse-Server, mit denen es Kontakt hat (letzte Aktivität, Zustellerfolge und -fehler, Software). In webmin lässt sich ein Server mit Begründung sperren: Innerhalb von 30 Sekunden werden seine Aktivitäten abgewiesen und nichts mehr an ihn zugestellt; seine Follower bleiben gespeichert, so dass ein Entsperren alles wiederherstellt.

**Eingehende Veranstaltungen.** Ob dansal Veranstaltungen anderer Instanzen speichert, steuert `relay_mode`: bei `broadcast` werden sie ignoriert, bei `bidirectional` nur von Accounts gespeichert, denen ein lokaler Account folgt. Fediverse-Konten als echte Importquelle sind davon getrennt, siehe [Veranstaltungsimport](Veranstaltungsimport#fediverse-konten-als-quelle).

Die Organisationsseite selbst (`/org/<slug>`) ist gleichzeitig die Profilseite des Accounts – Beschreibung, Profil- und Bannerbild sowie Kontaktangaben aus der [Organisation](Datenstruktur#organisation) werden direkt als Fediverse-Profil ausgeliefert.

Wie dansal sich gegenüber anderen Fediverse-Servern im Detail verhält, beschreibt [FEDERATION.md](https://github.com/ademant/dansal/blob/main/FEDERATION.md).

## Telegram-Gruppen

Ein Telegram-Bot kann neue Veranstaltungen in einer Gruppe der Instanz ankündigen; zusätzlich kann jede Organisation auf ihrer Bearbeitungsseite eine eigene Gruppe eintragen. Beim Einschalten prüft dansal zuerst bei Telegram, ob der Bot dort schreiben darf.

Die Ankündigungen laufen nicht über einzelne Speicher-Aktionen, sondern über einen Abgleich in der API: Jede Minute werden alle veröffentlichten, noch nicht begonnenen Veranstaltungen mit den bereits gesendeten Nachrichten verglichen. Dadurch ist jeder Schreibweg abgedeckt (Formular, API, Import):
* neue Veranstaltung → neue Nachricht
* geändert → die Nachricht wird bearbeitet
* abgesagt → bearbeitet, plus ein kurzer Hinweis als Antwort
* gelöscht oder nicht mehr veröffentlicht → die Nachricht wird zu einem „entfernt“-Hinweis
* zu einer anderen Organisation verschoben → Hinweis in der alten Gruppe, neue Nachricht in der neuen

Nachrichten werden nie gelöscht. Beim ersten Einschalten einer Gruppe wird **nichts nachgeholt**: Bereits veröffentlichte Veranstaltungen werden übersprungen, angekündigt wird nur, was danach erscheint. Je Gruppe gehen höchstens 15 Nachrichten pro Minute hinaus; der Rest folgt im nächsten Durchlauf.

## Matrix-Raum je Veranstaltung

Optional bekommt jede veröffentlichte Veranstaltung einen öffentlichen Matrix-Raum, der ihre [Pinnwand](Home) spiegelt. Der Raum entsteht beim ersten Klick auf „Im Matrix-Chat besprechen“ oder beim ersten Pinnwand-Eintrag. Jeder Eintrag erscheint dort mit Art, Ort, Personenzahl, Text und Link – **nie mit Kontaktdaten**; Änderungen werden nachgezogen, gelöschte oder abgelaufene Einträge entfernt. Mitglieder der Organisation mit bestätigter Matrix-ID werden Moderatoren.

Einige Tage nach der Veranstaltung (Standard 30) wird der Raum geschlossen: Hat ihn jemand außer dem Bot betreten, bekommt er eine Abschlussnachricht und wird schreibgeschützt; sonst verlässt der Bot ihn und er verschwindet.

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
| Monatskalender | `/embed/month` | ein Monat als Kalenderraster (Mo–So) |
| Zeitplan | `/embed/timetable/<id>` | der vollständige Zeitplan einer Veranstaltung (mehrere Räume/Tage) |
| Sammlung | `/embed/collection/<slug>` | die Veranstaltungen einer [Sammlung](#sammlungen) |

Alle Widgets lassen sich per Adresszeile filtern, z. B. auf eine Organisation (`?org=<slug>`, mehrfach angebbar), einen Ort (`?location=<id>`) oder eine Sprache (`?lang=de`). Liste, Ticker, Kombi- und Monatskalender kennen außerdem `?tags=` (mindestens eines der Tags), `?country=` (Land als ISO-Code) und einen Umkreis (`?lat=…&lon=…&radius_km=…`). Alle Filter werden mit UND verknüpft; ein Wert, der auf nichts passt, wird ignoriert statt einen Fehler auszulösen. Eine vollständige, maschinenlesbare Liste aller Widgets und ihrer Parameter steht unter `/embed/manifest.json` – praktisch für Entwickler, die eine eigene Integration bauen (z. B. das WordPress-Plugin **wp-dansal**, das genau darüber seine Einstellungsseite aufbaut).

**Beispiel** – die nächsten fünf Termine einer Organisation einbetten:

```html
<iframe
  src="https://<instanz-domain>/embed/next?org=<slug>&count=5"
  style="width:100%; border:0; height:400px" loading="lazy">
</iframe>
```

Die Anzeigesprache lässt sich per `lang`-Parameter fest vorgeben; ohne diesen Parameter wird sie wie auf der übrigen Plattform aus Cookie bzw. Browsereinstellung des Besuchers ermittelt. Die Widgets sind, wie die restliche Plattform, für mobile Bildschirme optimiert.

## Sammlungen

Eine **Sammlung** ist eine von Administratoren angelegte, benannte Veranstaltungsansicht – z. B. „Balfolk im Westen“: Tags (mit Ausschlüssen), Organisationen, Orte samt Räumen, Feed-Quellen, ein Umkreis oder Kartenausschnitt, Länder/Regionen und ein Vorschauzeitraum. Der Filter liegt in der API, nicht im Web-Frontend; deshalb zeigen die Seite `/c/<slug>`, ihre Feeds (`/c/<slug>.ics|.rss|.json`), das Widget `/embed/collection/<slug>` und die Bildschirmanzeige `/display?collection=<slug>` immer genau dieselben Veranstaltungen. Sammlungen können als Links über der Karte der Startseite erscheinen.

## Bildschirmanzeige, Agenda und Druck

**`/display`** ist eine eigenständige Vollbildseite für unbeaufsichtigte Bildschirme (Foyer, Bar, Info-Punkt eines Festivals): keine Navigation, kein Cookie-Hinweis, nicht für Suchmaschinen. Alles wird über die Adresse eingestellt – Organisation, Tags, Ort, Umkreis, Sammlung, Zeitraum, Sekunden je Seite, Hell/Dunkel, Sprache – so dass ein Bildschirm nur ein Lesezeichen öffnen muss. Es gibt drei Modi:
* `rotate` – eine Veranstaltung je Seite mit Bild, Zeit, Ort, Musikern/Anleitern, Beschreibung und QR-Code
* `list` – mehrere Zeilen je Seite, mit Kopfzeile (Banner der Organisation bzw. Name der Auswahl) und Seitenbalken
* `timetable` – der Zeitplan einer Veranstaltung, ein Tag je Seite, mit Markierung der laufenden Einheit

Die Seite lädt ihre Daten alle 10 Minuten neu und lässt sich als eigene App im Vollbild installieren. Organisations- und Ortsseiten haben ein Formular, das die passende Adresse zusammenstellt.

**`/agenda`** listet die nächsten sieben Tage nach Tagen gruppiert, zum Ausdrucken oder Teilen; sie kennt dieselben Filter wie die Widgets.

**Bilder und Druck.** Zu den nächsten Veranstaltungen einer Organisation lassen sich ein Bild bzw. Poster erzeugen (z. B. für soziale Medien oder einen Aushang), und der Zeitplan einer Veranstaltung lässt sich je Tag als SVG im A4-Format (Hoch-/Querformat, hell/dunkel) herunterladen und weiterbearbeiten. Für Gruppen und soziale Medien bietet die Veranstaltungsseite außerdem einen fertigen Text zum Kopieren an.
