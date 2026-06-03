# dansal Wiki

Willkommen im dansal Wiki! dansal ist ein umfassendes Kalender- und Event-Management-System mit leistungsstarken Importfunktionen. Merkmale des Kalenders:
- Darstellung auf einer Karte
- Umfangreiche Details konfigurierbar:
  - Gestaffelte Eintrittspreise
  - Typ (Ball, Workshop, Festival)
  - Tanzstil (Balfolk, Tango, Salsa etc.)
  - Mitbringbuffet oder Restaurant / Getränkeverkauf oder eigene Getränke
- Veranstaltungsorte lassen sich separat verwalten und sind in den Veranstaltungen sichtbar:
  - Parkplätze
  - Tanzboden
  - Barrierefreiheit
  - Koordinaten
- Schwarzes Brett für Mitfahrgelegenheiten / Tickettausch / Lost & Found etc.

Kernziel ist, den Veranstaltern möglichst wenig Orte zu bieten, worüber Veranstaltungen veröffentlicht werden. Wenn die eigene Webseite bereits Export von Veranstaltungen bietet, reicht es, diesen Link hier zu integrieren. Der Veranstalter muss dann nur noch die eigene Seite verwalten und neue Veranstaltungen werden automatisch hier dargestellt.

## Importmöglichkeiten

dansal unterstützt mehrere Importmethoden, um Tanzveranstaltungen zu integrieren:

### 1. Fetch-Quellen von bestehenden Kalendern
- Persistente externe Kalender-Feeds, z.B. eigener Webkalender mit iCal-Link
- Update-Erkennung, wenn sich z.B. die Uhrzeiten ändern.
- Geplante automatische Importe
- Typ-Auto-Erkennung (ical/folkdance-json)
- Organisations- und Tag-Zuweisung
- Manuelle Trigger-Fähigkeit

### 2. iCal-Import einzelner Veranstaltungen
- Standard-`.ics`-Datei-Upload über API
- Automatische Feldzuordnung (SUMMARY → Titel, DTSTART → Startzeit, etc.)
- Organisator-Erkennung und Organisationserstellung
- Bildanhang-Handhabung

### 3. Manuelles Anlegen
- Schnelles Erstellen mit Vorlagen

### 3. Folkdance.json-Import
- Spezialisiertes Format für Folktanz-Events
- Automatische Typenerkennung über HEAD-Anfrage
- Tag- und Organisationszuweisung
- Massenimport-Fähigkeit

### 4. API-basierter Import
- JSON-Erstellung einzelner Events
- JSON-Event-Serien (geteilter Titel/Ort, mehrere Daten)
- Massen-JSON-Array-Upload
- Automatische Deduplizierung über UID

## Für den Nutzer
### Übersichtseite
Auf der Startseite wird eine große Karte mit den Veranstaltungen dargestellt, die in der ausgewählten Woche stattfinden. Diese sind tagesweise in der Tabelle darunter aufgelistet. Auf Mobilgeräte kann die Woche durch Wischen gewechselt werden; auf Desktop-Rechnern werden hierzu Pfeile verwendet. Zusätzlich ist rechts (nur Desktop) ein kleiner Monatskalender eingeblendet mit Markierungen für Tage, an denen Veranstaltungen stattfinden.

Ganz unten werden in einer Tabelle alle künftigen Veranstaltungen dargestellt. Dies kann über Land/Region/Ortsauswahl eingeschränkt werden.

### Veranstaltungsdetails
Zu den Veranstaltungen werden hier die wichtigsten Informationen auch als Piktogramme eingeblendet. Über einen Link gelangt der Nutzer zu Detail-Informationen zu der Veranstaltungen, u.a. Zeitplan (wenn hinterlegt), Eintrittspreise und Link zur ursprünglichen Ankündigung auf Seiten des Veranstalters. Auf der rechten Seite ist eine kleine Karte, wo unterhalb ein kleines Icon zu einer Routenberechnung bei Openstreetmap führt.

### Schwarzes Brett
Zu den Veranstaltungen lassen sich Nachrichten hinterlegen, z.B. Suche / Anbieten von Mitfahrgelegenheiten, Tickettausch und Weiteres.

Um eine neue Anfrage zu stellen, wird lediglich eine E-Mail-Adresse benötigt, die komplett anonymisiert sein darf wie "mazurka@nurfuerspam.de". Bei GMX lassen sich z.B. zusätzliche E-Mail-Adressen einrichten, die keinen Bezug zur Person erkennen lassen.

Zur Vermeidung von Spam wird die hinterlegte E-Mail-Adresse verifiziert. Damit ist auch sichergestellt, dass Kontaktversuche zugestellt werden können. Die E-Mailadresse wird nur für diese Nachricht verwendet. Nach Ende einer Veranstaltung wird der Eintrag mit der hinterlegten E-Mail-Adresse gelöscht.

Wenn jemand auf diese Nachricht antworten möchte, muss auch eine E-Mail-Adresse hinterlegt werden mit einem Text. Nach Überprüfung der E-Mail-Adresse wird die Nachricht mit E-Mail-Adresse an den Verfasser weitergeleitet, damit beide außerhalb des System sich absprechen können. Die Nachricht der Antwort wird nicht gespeichert.

## Für Veranstalter
### Importmöglichkeiten
Liegt bereits eine eigene Webseite vor, worüber Veranstaltungen über iCal verfügbar sind, können die Veranstaltungen automatisiert eingebunden werden. Durch Zuweisung des Links zu einem Veranstaltungsort und zu Vorlagen lassen sich Veranstaltungsdaten zufügen, die in iCal nicht dargestellt werden können. Beispielsweise gestaffelte Eintrittspreise, Zeitpläne aus Workshop vor dem Ball oder ob Getränke mitgebracht werden dürfen.

Wird die Veranstaltung geändert, z.B. neuer Titel oder Beschreibung, müssen diese nur auf der eigenen Webseite aktualisiert werden. Die Änderungen werden dann automatisch übernommen (zu bestimmten Zeiten).

### Direkte Eingabe
Unabhängig davon lassen sich Veranstaltungen auch direkt eingeben. Verwaltet werden Veranstaltungsorte separat, so dass bei regelmäßigen Veranstaltungen nur noch wenige Informationen eingetragen werden müssen, wie Datum / Uhrzeit und Beschreibung.

Eine Veranstaltung kann ein Ball, Workshop oder Festival sein. Workshop sind eigenständige Lernangebote ohne anschließendem Ball. Tanzeinführungen vor einem Ball können im Zeitplan explizit ausgewiesen werden. Zudem kann noch hinterlegt werden, ob die Veranstaltung im Freien (Open-Air) stattfindet. Neben den üblichen Informationen wie Titel, Beschreibung und Datum/Uhrzeit lassen sich noch folgende Informationen einpflegen:
- Webseite
- Verfügbarkeit (lässt sich ändern zu begrenzt und später zu ausverkauft)
- Musiker
- Tanzstil, neben Balfolk auch Tango, Salsa, Balkan oder andere
- Attribute des Veranstaltungsort können übernommen oder verändert werden (Barrierefreiheit, Bar, Restaurant)
- Kontaktinfo für die Veranstaltung
- Essen / Getränke, ob eigene Verpflegung erwünscht ist oder aufgrund des Veranstaltungsort dort gekauft werden sollte
- Tanboden, wie Parkett oder Gras
- Detailierter Zeitplan

### Vorlagen
Diese Angaben können als Vorlage für andere Veranstaltungen gespeichert werden. Neue Veranstaltungen können dann mit dieser Vorlage vorausgefüllt werden. Oder es lassen sich bestehende Veranstaltungen klonen. In beiden Fällen wird das Datum nicht übernommen und muss aktiv gesetzt werden.

### Veranstaltungsorte
Eigenschaften des Ortes werden getrennt verwaltet und können von verschiedenen Organisatoren für unterschiedliche Veranstaltungen übernommen werden.

Kerneigenschaft eines Veranstaltungsortes ist neben der Adresse die Koordinaten. Damit kann der Ort auf der Karte dargestellt werden.

Zusätzlich lässt sich die Barrierefreiheit definieren. Diese kann für eine Veranstaltung geändert werden. Wenn der Raum selbst nicht für Rollstuhlfahrer zugänglich ist, die Veranstaltung aber im Innenhof stattfindet, wo Rollstuhlfahrer teilnehmen können.

Ebenso kann angegeben werden, ob Parkplätze zu dem Ort vorhanden sind, ob diese kostenpflichtig oder frei zugänglich sind. Und die Eigenschaft des Tanzbodens kann ausgewählt werden.
## Schnellstart

1. **Organisation einrichten**: Erstellen oder importieren Sie Ihr Organisationsprofil
2. **Events importieren**: Verwenden Sie eine der oben genannten Importmethoden
3. **Benachrichtigungen konfigurieren**: Richten Sie E-Mail-, Telegram- oder Matrix-Alarme ein
4. **Events veröffentlichen**: Machen Sie Events für die Öffentlichkeit sichtbar

## Hauptmerkmale

- Mehrkanal-Benachrichtigungen (E-Mail, Telegram, Matrix)
- Rollenbasierte Zugriffskontrolle (Admin, Benutzer, Publisher, Viewer)
- Geospatiale Event-Entdeckung
- ActivityPub-Föderationsunterstützung
- Umfassende Admin-CLI-Tools
- Mehrsprachige Oberfläche (8 Sprachen)

## Hilfe erhalten

- API-Dokumentation für technische Details prüfen
- `dansal_admin help` für CLI-Befehle verwenden
- Admin-Dokumentation für Einrichtungshinweise überprüfen