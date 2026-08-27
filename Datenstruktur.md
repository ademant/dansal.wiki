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
* Bild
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
Als Bezeichnung wird Organisation verwendet, da die Balfolk-Szene verschiedentlich organisiert ist: Mal sind es Folkclub, manchmal Balfolk-Vereine, manchmal aber auch nur einzelne Personen, die vor Ort Tanzen ermöglichen.
* Name
* Kurzname für Veröffentlichung in der Mastodon-Welt verwendet
* Beschreibung (Markdown wird unterstützt)
* Bannerbild
* Profilbild
* Webseite: Link zur eigenen Webseite mit weitergehenden Informationen
* Kontaktperson, die für die Organisation ansprechbar ist
* Kontakt E-Mail-Adresse, unter welche Kontakt mit dem Verein aufgenommen werden kann.
* Wikidata ID, falls der Verein ein ID bei der Wikidata besitzt
* Mastodon: Externer Mastodon-Account, über den Informationen verbreitet werden
* Instagram-Profil
* Facebook-Seite
* Verschiedene Chat-Kanäle:
** Telegram
** Signal
** WhatsApp
** Threema
** Matrix
** Mailingliste

Einer Organisation können verschiedene Nutzer zugewiesen werden, welche Objekte anlegen und verändern können, die dieser Organisation zugewiesen sind.

Einer Organisation können mehrere Orte zugewiesen werden. Dies hat lediglich die Konsequenz, dass diese Orte von den Nutzern verwaltet werden können.

## Musiker
Musiker sind ein eigenständiges Objekt, das Veranstaltungen zugewiesen werden können. Die Plattform kann zwar eigene Informationen zu Musikern speichern, fokusiert sich aber auf Links zu anderen Seiten, da die Infos hier nicht zwangsweise aktualisiert werden:
* Name
* Kurzname
* Herkunftsland
* Gründungsjahr
* Beschreibung
* Genre
* Biografie
* Mitglieder
* veröffentlichte Alben
* Links zu sozialen Medien:
** Mastodon
** Instagram
** Facebook
** Soundcloud
** Spotify
** Deezer
* Foto
* Profilbild
* Webseite
* Kontakt E-Mail
* Musicbrainz-ID (über Suchfeld zu ermitteln und zuzuweisen)
* Wikidata-ID, wenn zu der Gruppe schon eine Wikidata-ID existiert
* Discogs-ID, die über ein Suchfeld ermittelt werden kann.

## Anleiter
Um auch für Schulungstermine Namen anbieten zu können, werden auch Anleiter als Objekte verwaltet, auch wenn diese deutlich weniger Informationen umfassen können:
* Name
* Biografie
* Webseite
* Kontakt E-Mail
* Mastodon
* Instagram
* Facebook
* Profilbild

# Zusatzobjekte
## Nutzer
Für die Verwaltung der Objekte existieren Nutzer, die neue Objekte anlegen und verändern können.

## Tabelle mit Eintrittspreisen
Bei Veranstaltungen reicht eine einfache Angabe oft nicht aus. Sobald ein Eintritt erhoben wird, gibt es oft einen ermäßigten Tarif. In diesen Fällen wird zu einer Veranstaltung (auch einer Vorlage oder Serie) eine Tabelle mit Eintrittspreisen hinterlegt, wo jede Situation mit einem festen Betrag hinterlegt wird, z.B. normaler Eintritt, ermäßigter Eintritt, erhöhter Eintritt für Förderer, Vorverkaufspreis.

Auch, wenn eine Veranstaltung aus mehreren Teilen besteht, kann hier unterschieden werden, wie der Preis bei Nutzung verschiedener Blöcke (Nur Ball, Ball + 1 Workshop, Ball + 2 Workshops) aussieht.

## Zeitplan
Die meisten Veranstaltungen bestehen nur aus einer Veranstaltung mit definiertem Anfang und Ende. Bei vielen Veranstaltungen wird vor dem Ball ein Tanzkurs angeboten. Dies kann über einen einfachen Zeitplan abgebildet werden, wo zunächst der Tanzkurs zeitlich eingeordnet wird. Auch eine anschließende Session kann abgebildet werden, zum Beispiel:

15:00-16:00 Tanzkurs

16:00-18:00 Ball

18:00-20:00 Session

Der Zeitplan kann aber noch deutlich mehr umfassen, wozu ein eigenes Bearbeitungsfenster existiert. Bei mehrtägigen Veranstaltung kann ein Plan für jeden Tag eingetragen werden und zu jedem Eintrag Musiker oder Anleiter zugewiesen werden, sowie eine Beschreibung. Ein Workshop-Wochenende mit mehreren Kursen kann hier detailiert beschrieben werden.

Zudem können mehrere Räume und/oder Gebäude verwendet werden, um auch parallel stattfindende Kurse oder Bälle abbilden zu können.

## ical-Quellen
Ziel der Plattform ist es, den Veranstaltern möglichst viel Arbeit bei der Veröffentlichung der Veranstaltung abzunehmen. Wenn die Veranstaltung schon auf der eigenen Webseite veröffentlich wird, kann diese Veranstaltung unter bestimmten Umständen automatisch eingelesen werden. Der Standard hierzu nennt sich iCal, wobei auch JSON als Format verwendet wird.

Werden die Termine auf der eigenen Seite über ein Event-Managin Plugin erstellt, wird in der Regel diese über ein iCal-Link zur Verfügung gestellt. Dieser Link beinhaltet alle zukünftigen Termine in einer maschinenlesbaren Form, die hier eingelesen werden.

* URL des Feeds
* Typ (iCal, JSON, RSS)
* Tags, die jedem Element zugefügt werden
* Organisation, die allen importierten Veranstaltungen zugewiesen werden
* TanzStil als Vorgabe
* Vorlage, die verwendet wird, um leere Elemente zu füllen (z.B. Eintrittspreise)

Einem Feed sind einige Aktionen zugeordnet:
* Testen der Einstellungen mit Einladen der Veranstaltungen und Kontrolle, ob alle Elemente verarbeitet werden können
* Abrufen / Importieren der Veranstaltungen

Beim Importieren besteht die Möglichkeit, die Orte in der Datei einzelnen Orten in der Datenbank zuzuordnen, falls dies nicht automatisch erfolgt.

## Vorlagen
Vorlagen haben einen reduzierten Umfang von Veranstaltungen. Sie erleichtern das Anlagen von Veranstaltungen, indem häufig genutzte Informationen schon vorab definiert werden können und nur noch Abweichungen eingetragen werden, wie Datum/Uhrzeit und Beschreibung.

## Serien
Terminserien gehen über Vorlagen hinaus. Die Veranstaltungen sind zunächst vollkommen eigenständig. In der Terminserie werden allgemeine Daten hinterlegt, wie Ort und Uhrzeit. Dann kann bei einer Serie ein neuer Termin leicht zugefügt werden, zu dem nur noch ein Datum eingefügt werden muss.

Serien haben eine Eigenschaft, dass in der Serienverwaltung die Beschreibung der einzelnen Termine leicht verwaltet werden können. Somit lässt sich hier schnell planen, welches Thema an einem einzelnen Lernabend vermittelt werden soll. Zudem gibt es die Möglichkeit einen Link zu erstellen, mit dem z.B. eine Gruppe anonym die Beschreibungen der einzelnen Veranstaltungen anpassen können. In einer Gruppe kann somit jeder einzelne sich einen Termin aussuchen und inhaltlich gestalten.
