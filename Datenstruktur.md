Als Veranstaltungsplattform sind Veranstaltungen das zentrale Element. Um verschiedene Daten besser verwalten zu können, die übergreifend genutzt werden, sind die Daten in verschiedene Objekte unterteilt:
* **Veranstaltung** umfasst konkrete Information, wie Datum/Uhrzeit und Beschreibung
* **Ort**: An einem Ort werden häufiger Veranstaltungen durchgeführt, so dass deren Eigenschaften, wie Adresse (Koordinaten für Kartendarstellung), Parkplatzsituation und Tanzboden nur einmal eingetragen werden müssen. Diese werden dann für alle Veranstaltungen an diesem Ort durchgereicht.
* **Organisation** oder Folkclub oder vereinsfreie Balfolk-Personen, die Veranstaltungen durchführen und teils verschiedene Räume nutzen können. Primär die Kontaktdaten werden der Veranstaltung weitergereicht.
* **Musiker** umfassen zusätzliche Informationen zu der eingeladenen Gruppe mit Verweis auf zentrale Datenbanken wie MusicBrainz.
* **Anleiter** sowohl für Tanz als auch Musik werden Anleiter erfasst, die einer Veranstaltung zugeordnet werden können.

Neben diesen offensichtlichen Objekten gibt es noch weitere, die einzelne Veranstaltungen erweitern können:
* **Tabelle mit Eintrittspreisen**, wenn neben normalem Eintritt auch ermäßigter Eintritt möglich ist oder Vorverkaufspreise existieren
* **Zeitplan**, wenn eine Veranstaltung mehrere zeitlich getrennte Abschnitte umfasst und evtl. auch mehrere Räume umfasst, kann ein Zeitplan angelegt werden.
* **iCal-Quellen** Einzelne Webseiten bieten ical-Links an, in denen zukünftige Termine veröffentlicht werden und mit dansal importiert werden können. Diese Quellen werden entsprechend verwaltet.
* **Vorlagen**, um Veranstaltungen vereinfacht zu erstellen, in der schon wichtige Daten enthalten sind.
* **Serien** bestehen aus verschiedenen gleichartigen Veranstaltungen. Eine Serie bietet einige Vereinfachungen an, um beispielsweise vereinfacht neue Termine zuzufügen.

# Kernobjekte
## Veranstaltungen
Die ist das zentrale Objekt, welches mit anderen Objekten verknüpft werden kann. In einer Veranstaltung werden die Informationen erfasst, welche diese charakterisiert und andere Objekte mit dieser Veranstaltung verknüpft.
Inhalt einer Veranstaltung:
* Titel
* Datum/Uhrzeit
* Veranstaltungsart:
** Ball: Tanzveranstaltung mit i.d.R. Live-Musik
** Tanz/Musikworkshop: Veranstaltung, um Tanz oder Musikinstrument besser zu beherrschen
** Festival: Größere Veranstaltung, oft über mehrere Tage und/oder mit mehreren Orten
** Open Air: zusätzlich kann hierüber eine Veranstaltung als Open Air gekennzeichnet werden
** Session: Speziell für Musiker, die das freie Zusammenspiel mit anderen Musikern üben wollen.
** Konzert: Primär als Musikveranstaltung ohne Tanz gedacht.
* Status:
** Veröffentlicht: wird in Karten und Listen angezeigt
** Abgesagt: Veranstaltungen sollten nicht gelöscht werden, sondern lieber als abgesagt markiert werden.
* Beschreibung der Veranstaltung, die mit Markdown-Syntax und einfachen HTML-Elementen versehen werden können.
* Webseite als Link
* Organisation als Link zum Veranstalter
* Ort als Link zum Ort, mit Karteninformationen (wenn vorhanden, gezielt ein Raum)
* Eintritt mit Auswahlmöglichkeit für kostenlose/spendenbasierte Veranstaltung oder mit Eintrittspreis (komplexere über Tabelle)
* Buchungslink zur separaten Webseite für Ticketbuchung
* Grobe Verfügbarkeit (Normal, nur noch begrenzte Tickets verfügbar oder schon ausverkauft)
* Anzahl Gesamttickets
* Tanzstil, mit einer Auswahl an Tanzstilen, die auf der Plattform vorgesehen sind.
* Essen: Ob eigenes Essen erlaubt wird, Mitbringbuffet organisiert wird oder Essen vor Ort gekauft werden sollte
* Getränke: Ebenso für Getränke, ob diese mitgebracht werden dürfen oder vor Ort gekauft werden müssen.

Zusätzlich zu diesen Informationen gibt es verschiedene Aktionen:
* Klonen: Aus der vorhandenen Veranstaltung wird eine neue geklont. Lediglich Datum wird gelöscht und muss neu eingetragen werden.
* Zusammenführen: Liegen zwei Kopien einer Veranstaltung vor, können bei zu einer Veranstaltung zusammengeführt werden.
* Vorlage: Aus einer Veranstaltung kann eine Vorlage für neue Veranstaltungen oder für den automatischen Import über iCal-Links verwendet werden.
* Terminserie: Die Veranstaltung kann als Basis einer Terminserie dienen oder die Veranstaltung kann einer existierenden Serie zugefügt werden.
* Absagen: Veranstaltung wird als abgesagt markiert.

## Orte
An einem Ort können viele Veranstaltungen über die Zeit durchgeführt werden, so dass die Eigenschaften des Ortes hier zentral verwaltet werden:
* Name / Kurzname
* Adresse (Strasse, PLZ, Ort, Land, ISO-Code, Bundesland)
* Koordinaten zur Darstellung auf der Karte
* (im Hintergrund) OSM-ID: ID in der Openstreetmap Datenbank
* Barrierefreiheit: Rollstuhlgerecht, Hörschleife, Sehbehintertengerecht
* Parkplatzsituation
* Bodenbelag
* Straßenschuhe erlaubt bzw. verboten.
* Lageplan (bei mehreren Räumen)
* zusätzliche Informationen
* Räume werden unten nochmal detailierter beschrieben
* Zuordnung zu einer oder mehreren Organisationen / Vereinen

Dieser Ort ist zunächst als Gebäude im System hinterlegt und für die meisten Veranstaltungen ist das Gebäude ausreichend, um die Tanzveranstaltung zu finden. Bei einzelnen Veranstaltungen macht es Sinn, einzelne Räume anzulegen. Dies sind in der Tabelle eigene Orte mit einer Eltern-Kind-Relation zu dem Gebäude. Jeder Raum ist zwingend einem Gebäude zugeordnet und kann sich in dem Bodenbelag, Kapazität, Größe und Barrierefreiheit unterscheiden.

Um die Räume auch visuell darzustellen, kann einem Gebäude ein Lageplan hinterlegt werden, wo die einzelnen Räume markiert werden können.

Dies kann bei einem Festival genutzt werden, um parallel stattfindende Workshops darzustellen.

## Organisationen
## Musiker
## Anleiter

# Zusatzobjekte
## Tabelle mit Eintrittspreisen
## Zeitplan
## ical-Quellen
## Vorlagen
## Serien