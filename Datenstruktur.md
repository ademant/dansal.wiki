# Datenmodell von dansal

![](dansal_overview_datastructure.jpg)

Als Veranstaltungsplattform ist die **Veranstaltung** das zentrale Element. Damit wiederkehrende Angaben nicht bei jeder Veranstaltung neu erfasst werden müssen, werden Informationen auf verschiedene Objekte verteilt, wie Veranstaltungsort.

## Kernobjekte

* **Veranstaltung** – die konkrete Durchführung mit Datum/Uhrzeit, Beschreibung und allen weiteren Details
* **Ort** – ein Gebäude (optional mit einzelnen Räumen), an dem regelmäßig Veranstaltungen stattfinden; Adresse, Koordinaten, Parkplatzsituation und Tanzboden werden dort einmal gepflegt und an alle Veranstaltungen an diesem Ort durchgereicht
* **Organisation** – Folkclub, Verein oder auch einzelne Personen ohne Vereinsstruktur, die Veranstaltungen durchführen; primär werden Kontaktdaten an die Veranstaltung durchgereicht
* **Musiker** – die eingeladene Gruppe oder Band, mit Verweisen auf zentrale Datenbanken wie MusicBrainz
* **Anleiter** – Personen, die Tanz- oder Musikworkshops leiten und einer Veranstaltung zugeordnet werden können

Daneben gibt es Zusatzobjekte, die einzelne Veranstaltungen erweitern oder ihre Verwaltung vereinfachen:

* **Eintrittspreise** – eine Tabelle, wenn neben dem normalen Eintritt noch ermäßigte Tarife oder Vorverkaufspreise existieren
* **Zeitplan** – wenn eine Veranstaltung aus mehreren zeitlich (und ggf. räumlich) getrennten Abschnitten besteht
* **iCal-/JSON-Quellen** – externe Feeds, aus denen Veranstaltungen automatisch importiert werden
* **Vorlagen** – vorausgefüllte Angaben, um neue Veranstaltungen schneller anzulegen
* **Serien** – mehrere gleichartige Veranstaltungen, die sich z. B. regelmäßige neue Termine teilen
* **Sammlungen** – benannte, gefilterte Veranstaltungsansichten mit eigener Seite, Feeds, Widget und Bildschirmanzeige

---

## Veranstaltung

Die Veranstaltung ist das zentrale Objekt, mit dem alle anderen Objekte verknüpft werden können.

**Grunddaten:**
* Titel, Bild
* Datum/Uhrzeit (Start, optional Ende)
* Beschreibung, formatierbar mit Markdown und einfachen HTML-Elementen
* Webseite als Link
* Organisation als Veranstalter
* Ort (Gebäude oder – wenn vorhanden – gezielt ein einzelner Raum), inklusive Karteninformationen
* Teilnahmeform: vor Ort, online oder hybrid; bei online/hybrid zusätzlich ein Link (Stream, Videokonferenz)

**Status:**
* *Veröffentlicht* – erscheint auf Karte und in Listen
* *Abgesagt* – eine abgesagte Veranstaltung wird nicht gelöscht, sondern bleibt mit entsprechendem Hinweis sichtbar

**Kategorisierung über Tags:** Statt einzelner fester Ja/Nein-Felder wird eine Veranstaltung über ein Tag-System eingeordnet, das drei Kategorien kombiniert:

| Kategorie | Bedeutung | Werte |
|---|---|---|
| Format | Art der Veranstaltung | Ball, Fest Noz, Session, Konzert, Festival, Open Air, Workshop, Musikkurs |
| Typ | Art eines Workshops | Tanz-Workshop, Musiker-Workshop |
| Niveau | Erwartetes Vorwissen | Anfänger, Fortgeschrittene, Profis |

Eine Veranstaltung kann mehrere Tags gleichzeitig tragen (z. B. Ball + Workshop), da beides oft kombiniert stattfindet. Zusätzlich existiert ein separates, älteres Schwierigkeitsfeld speziell für Workshops (Anfänger/Fortgeschritten/Profi), das schrittweise durch die Niveau-Tags abgelöst wird.

**Weitere Angaben:**
* Tanzstil(e), ausgewählt aus der auf der Instanz gepflegten Liste an Tänzen
* Eintritt: kostenlos, spendenbasiert oder mit Preis (für mehrere Preisstufen siehe [Eintrittspreise](#eintrittspreise))
* Buchungslink zu einer externen Ticketseite
* Grobe Verfügbarkeit: normal, nur noch begrenzt Tickets verfügbar, oder ausverkauft; optional Gesamtzahl der Tickets
* Essen: eigenes Essen erlaubt, Mitbringbuffet organisiert, oder Essen wird vor Ort verkauft
* Getränke: analog zu Essen, mitgebracht oder vor Ort erhältlich
* Zeitplan, Eintrittspreis-Tabelle, Musiker und Anleiter als Verknüpfungen (siehe unten)

**Aktionen auf einer Veranstaltung:**
* **Klonen** – legt eine Kopie an, bei der nur das Datum gelöscht wird und neu eingetragen werden muss
* **Zusammenführen** – zwei Datensätze derselben Veranstaltung (z. B. durch Doppelimport entstanden) werden zu einem zusammengeführt
* **Als Vorlage speichern** – übernimmt die Angaben als [Vorlage](#vorlagen) für künftige Veranstaltungen oder den automatischen Import
* **Terminserie** – die Veranstaltung wird Basis einer neuen [Serie](#serien) oder einer bestehenden Serie zugeordnet
* **Absagen** – markiert die Veranstaltung als abgesagt, ohne sie zu löschen

## Ort

An einem Ort finden über die Zeit viele Veranstaltungen statt, daher werden seine Eigenschaften zentral an dieser einen Stelle gepflegt:

* Name / Kurzname
* Adresse (Straße, PLZ, Ort, Land inkl. ISO-Code, Bundesland/Region)
* Koordinaten zur Darstellung auf der Karte, im Hintergrund verknüpft mit der OpenStreetMap-ID
* Ausstattung und Barrierefreiheit: rollstuhlgerecht, Induktionsschleife, sehbehindertengerecht, rauchfrei, Ruheraum, Toiletten, Küche, Bar – jeweils dreiwertig: *ja*, *nein* oder *nicht angegeben*. „Nicht angegeben“ ist bewusst etwas anderes als „nein“: Fehlt die Angabe, weiß man es eben nicht. Ergänzend gibt es einen freien Hinweistext zur Barrierefreiheit
* Parkplatzsituation, Bodenbelag, ob Straßenschuhe erlaubt oder verboten sind
* Lageplan (bei mehreren Räumen) und weitere freie Zusatzinformationen
* Zuordnung zu einer oder mehreren Organisationen

Ein Ort wird zunächst als **Gebäude** angelegt; für die meisten Veranstaltungen reicht das bereits aus. Bei Häusern mit mehreren Sälen lassen sich zusätzlich einzelne **Räume** anlegen – das sind eigenständige Orte mit einer Eltern-Kind-Beziehung zum Gebäude. Jeder Raum ist zwingend einem Gebäude zugeordnet und kann sich bei Bodenbelag, Kapazität, Größe und Ausstattung vom Gebäude unterscheiden (die Ausstattung lässt sich direkt in der Raumliste je Raum umschalten); Adresse, Koordinaten und Parkplatzangaben übernimmt er automatisch vom übergeordneten Gebäude.

Um die Räume auch visuell darzustellen, kann einem Gebäude ein Lageplan hinterlegt werden, auf dem die einzelnen Räume markiert werden. Das ist besonders bei Festivals mit parallel stattfindenden Workshops in mehreren Räumen hilfreich.

## Organisation

Als Bezeichnung wird bewusst „Organisation" statt „Verein" verwendet, da die Balfolk-Szene unterschiedlich organisiert ist: mal ein eingetragener Folkclub, mal ein loser Balfolk-Kreis, mal auch nur eine einzelne Person, die vor Ort Tanzabende ermöglicht.

* Name, Kurzname (wird für die Veröffentlichung im Fediverse/Mastodon verwendet – jede Organisation ist dort ein eigener, folgbarer Account, siehe [Veranstaltungsexport](Veranstaltungsexport#fediverse-activitypub))
* Beschreibung (Markdown wird unterstützt), Profil- und Bannerbild
* Webseite mit weitergehenden Informationen
* Ansprechperson und Kontakt-E-Mail-Adresse
* Wikidata-ID, falls vorhanden
* Social Media: Mastodon, Instagram, Facebook
* Chat-Kanäle: Telegram, Signal, WhatsApp, Threema, Matrix, Mailingliste

* Eigene Telegram-Gruppe für Ankündigungen und die Wahl, ob ihre Veranstaltungen auch über das Relay der Instanz geteilt werden (siehe [Veranstaltungsexport](Veranstaltungsexport))

Einer Organisation können mehrere Nutzer zugewiesen werden, die dann Veranstaltungen, Orte und andere Objekte dieser Organisation anlegen und verändern dürfen. Ebenso können einer Organisation mehrere Orte zugewiesen werden – das hat zur Folge, dass diese Orte ebenfalls von den Nutzern der Organisation verwaltet werden können.

## Musiker

Musiker sind ein eigenständiges Objekt, das einer Veranstaltung zugewiesen werden kann. Die Plattform speichert zwar eigene Angaben, setzt aber vor allem auf Verlinkung zu externen Datenbanken, da Informationen dort aktueller gehalten werden als hier von Hand:

Fehlen Musiker, heißt das nicht automatisch, dass keine Live-Musik gespielt wird. Ein Veranstalter kann eine Veranstaltung ausdrücklich als **keine Live-Musik** kennzeichnen (Aufnahme, DJ oder Übungsabend); dann sind keine Musiker angegeben, und die Veranstaltung zeigt stattdessen „Aufnahme-Musik“. Ohne Musiker und ohne diese Kennzeichnung bleibt die Musik ungeklärt. Beides schließt sich aus: eine Veranstaltung mit gelisteten Musikern kann nicht zugleich als keine Live-Musik gelten.

* Name, Kurzname, Herkunftsland, Gründungsjahr
* Beschreibung, Genre, Biografie, Mitglieder, veröffentlichte Alben
* Foto und Profilbild
* Webseite, Kontakt-E-Mail
* Social Media & Streaming: Mastodon, Instagram, Facebook, Soundcloud, Spotify, Deezer
* Externe IDs, die über ein Suchfeld ermittelt und zugewiesen werden können: MusicBrainz-ID, Wikidata-ID, Discogs-ID
* Namensvarianten (z. B. „Foo and Bar“ für „Foo & Bar“): sie dienen nur dem Wiedererkennen beim Import und im Vorschlagsformular, angezeigt wird immer der Hauptname

Entstehen trotzdem zwei Datensätze für dieselbe Gruppe, führt ein Administrator sie zusammen: Wo beide verschiedene Werte haben, wählt er je Feld; Veranstaltungen, Zeitplaneinträge, Serien und Links wandern zum verbleibenden Eintrag, und der Name des anderen bleibt als Variante erhalten. Organisationen lassen sich auf dieselbe Weise zusammenführen.

## Anleiter

Für Tanz- und Musikschulungen werden Anleiter ebenfalls als eigenes Objekt verwaltet, allerdings mit deutlich weniger Angaben:

* Name, Biografie, Profilbild
* Webseite, Kontakt-E-Mail
* Mastodon, Instagram, Facebook

---

## Zusatzobjekte

### Nutzer

Für die Verwaltung der oben genannten Objekte gibt es Nutzerkonten mit unterschiedlichen Rollen (Administrator, Publisher, Benutzer) und daraus abgeleiteten Rechten – siehe dazu die [Startseite](Home) im Abschnitt „Rollenübersicht".

### Eintrittspreise

Eine einzelne Preisangabe reicht oft nicht: Sobald Eintritt erhoben wird, gibt es meist auch einen ermäßigten Tarif. In diesen Fällen wird der Veranstaltung (oder einer Vorlage bzw. Serie) eine Tabelle hinterlegt, in der jede Preisstufe mit einem festen Betrag eingetragen wird, z. B. normaler Eintritt, ermäßigter Eintritt, erhöhter Beitrag für Förderer oder Vorverkaufspreis.

Besteht eine Veranstaltung aus mehreren Teilen, lässt sich hier auch nach genutztem Umfang unterscheiden, z. B. „nur Ball", „Ball + 1 Workshop", „Ball + 2 Workshops".

### Zeitplan

Die meisten Veranstaltungen haben nur einen definierten Anfang und ein definiertes Ende. Findet vor dem Ball aber z. B. ein Tanzkurs statt, kann das über einen einfachen Zeitplan mit mehreren Abschnitten abgebildet werden:

```
15:00–16:00  Tanzkurs
16:00–18:00  Ball
18:00–20:00  Session
```

Der Zeitplan kann deutlich mehr abbilden als dieses einfache Beispiel – dafür gibt es ein eigenes Bearbeitungsfenster. Bei mehrtägigen Veranstaltungen lässt sich für jeden Tag ein eigener Plan anlegen, und zu jedem Eintrag können Musiker, Anleiter, Raum und eine Beschreibung zugewiesen werden. So lässt sich z. B. ein Workshop-Wochenende mit mehreren parallelen Kursen in verschiedenen Räumen und Gebäuden detailliert darstellen.

### iCal-/JSON-Quellen (Feeds)

Ziel der Plattform ist es, Veranstaltern möglichst viel Arbeit bei der Veröffentlichung abzunehmen. Wird eine Veranstaltung bereits auf einer eigenen Webseite gepflegt, kann sie unter bestimmten Umständen automatisch eingelesen werden. Der gängige Standard dafür heißt **iCal**; alternativ wird auch **JSON** unterstützt.

Nutzt eine Webseite ein Event-Management-Plugin, stellt dieses in der Regel einen iCal-Link mit allen zukünftigen Terminen in maschinenlesbarer Form bereit – dieser Link wird hier eingetragen und regelmäßig abgerufen.

Je Feed werden hinterlegt:
* URL des Feeds und Typ (iCal, JSON, RSS)
* Tags, die automatisch jeder importierten Veranstaltung zugewiesen werden
* Organisation, der alle importierten Veranstaltungen zugeordnet werden
* Tanzstil-Vorgabe
* Vorlage, die verwendet wird, um Felder zu füllen, die der Feed selbst nicht liefert (z. B. Eintrittspreise)

Zu einem Feed gehören zwei Aktionen: **Testen** lädt die Veranstaltungen probeweise und zeigt, ob alle Einträge verarbeitet werden können, **Abrufen/Importieren** übernimmt sie tatsächlich in die Datenbank. Beim Import können Orte aus der Feed-Datei einzelnen Orten in der Datenbank zugeordnet werden, falls das nicht automatisch gelingt – siehe dazu auch [Veranstaltungsimport](Veranstaltungsimport).

### Vorlagen

Vorlagen enthalten einen reduzierten Umfang an Veranstaltungsdaten. Sie erleichtern das Anlegen neuer Veranstaltungen, indem häufig wiederkehrende Angaben (z. B. Ort, Eintrittspreise, Beschreibungstext) schon vorab definiert sind und beim Anlegen nur noch die Abweichungen – meist Datum/Uhrzeit und ein kurzer Beschreibungstext – eingetragen werden müssen. Vorlagen werden sowohl beim manuellen Anlegen einer Veranstaltung als auch beim automatischen Import über [iCal-/JSON-Quellen](#ical-json-quellen-feeds) verwendet.

### Serien

Terminserien gehen über Vorlagen hinaus. Die einzelnen Veranstaltungen einer Serie bleiben vollkommen eigenständige Datensätze; in der Serie selbst werden lediglich gemeinsame Vorgaben wie Ort und Uhrzeit hinterlegt. Aus einer Serie heraus lässt sich ein neuer Termin mit wenigen Klicks anlegen, wozu meist nur noch ein Datum eingetragen werden muss.

Eine Serie speichert bewusst **keine Wiederholungsregel**. Für Besucher gibt es nur einen frei formulierten Rhythmus („jeden 2. und 4. Donnerstag, außer an Feiertagen“). Beim Anlegen hilft eine Regel („jeden 2. Donnerstag“, „alle 3 Wochen freitags“, auf Wunsch ohne gesetzliche Feiertage), die Datumsliste zu füllen; die erzeugten Termine sind danach gewöhnliche, einzeln änderbare Veranstaltungen. Eine Ausnahme wie „außer an Feiertagen“ ist damit automatisch richtig: Der Termin wird einfach nicht angelegt oder abgesagt.

Über die Serienverwaltung lassen sich die Beschreibungen der einzelnen Termine besonders schnell pflegen – praktisch, um z. B. das Thema jedes einzelnen Lernabends einer Kursreihe zu planen. Zusätzlich kann ein anonymer Bearbeitungslink erzeugt werden, mit dem z. B. eine Gruppe gemeinsam die Beschreibungen einzelner Termine pflegen kann: Jedes Mitglied sucht sich einen Termin aus und gestaltet ihn inhaltlich, ohne dass dafür ein eigenes Benutzerkonto nötig ist.

### Sammlungen

Eine Sammlung ist eine von Administratoren angelegte Veranstaltungsansicht mit Namen und Kurzadresse (`/c/<slug>`). Sie speichert nur einen Filter – Tags mit Ausschlüssen, Organisationen mit Ausschlüssen, Orte samt Räumen, Feed-Quellen, Umkreis oder Kartenausschnitt, Länder/Regionen und einen Vorschauzeitraum –, keine Liste von Veranstaltungen. Neue passende Veranstaltungen erscheinen also von selbst. Wo die Sammlung überall genutzt werden kann, steht unter [Veranstaltungsexport](Veranstaltungsexport#sammlungen).
