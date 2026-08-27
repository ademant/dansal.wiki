Veranstaltungen können über verschiedene Pfade in die Datenbank gelangen:
* Regelmäßig über iCal-Link
* Einzelveranstaltung importiert über iCal-Link
* Anlegen durch einen Nutzer
* anonymer Vorschlag

Die ersten beiden Methoden sind für Veranstalter gedacht, die bereits eine eigene Website verwalten, in der ihre Termine eingepflegt werden. Über iCal/JSON werden diese Termine hier kopiert und stehen einem größeren Publikum zur Verfügung. Werden die Veranstaltungen auf der eigentlichen Website aktualisiert, werden diese beim nächsten Import automatisch übernommen.

Kleinere Organisatoren, die keine Website mit Veranstaltungsmanagement verwenden, können ihre Termine hier einpflegen und auf ihrer eigenen Seite als iFrame einbetten.

Einzelne Veranstaltungen können auch anonym vorgeschlagen werden.

# iCal-Link für regelmäßige Importe
Intern als **Feed** bezeichnet, wird jeder iCal-Link verwaltet, wenn hierüber regelmäßig neue Veranstaltungen veröffentlicht werden. Als Datentyp kann neben iCal auch JSON oder RSS verwendet werden, die Verarbeitung ist fast identisch. Lediglich für die Zuordnung der einzelnen Felder werden modifizierte Routinen verwendet.

Der Link führt zum Download einer Text-Datei, in der alle Veranstaltungen prinzipiell lesbar beschrieben sind.

Der Import läuft wie folgt ab:
1. Download der Datei
2. Separierung der einzelnen Veranstaltungen
3. Erzeugung einer Datenstruktur und Füllen mit Informationen über diese Veranstaltung
4. Anhand des Ortes wird ein bereits gespeicherter Ort gesucht und der Veranstaltung zugeordnet. Wird kein Ort gefunden, wird ein neuer Ort angelegt.
5. Deduplikation der Veranstaltung: 
5.1 Ist in der ICal-Datei der Veranstaltung eine eindeutige Kennung zugewiesen (z.B. UUID), wird diese verwendet, um eine bereits existierende Veranstaltung zu finden
5.2 Ist bereits eine Veranstaltung mit dieser URL importiert, die am gleichen Ort, am gleichen Tag und innerhalb 3h Fenster stattfindet, wird diese verwendet
6. Prüfung, ob neue Veranstaltung importiert wird oder identische Veranstaltung vorliegt oder im iCal Änderungen vorhanden sind.
7. Kann ein iCal-Eintrag nicht eindeutig einer existierenden Veranstaltung zugeordnet werden, wird diese als mögliches Duplikat markiert.
8. Informationen, die diesem Feed zugeordnet sind (Organisation, Tanzstil oder auch Vorlage) werden in die Veranstaltung eingepflegt.
9. Eine neue Veranstaltung wird gespeichert oder Änderungen aus der iCal-Datei eingepflegt.

Alle Feeds können zeitgesteuert oder manuell neu eingelesen werden.

Beim manuellen einlesen des iCal-Link erfolgt eine Vorschau. Wenn es vorkommt, dass im iCal ein Ort nicht automatisch zugeordnet wird, obwohl der Ort vorhanden ist, kann dies manuell zugeordnet werden. Die Beschreibung des Ortes wird gespeichert, so dass künftig dieser Ort zugewiesen werden kann.

# iCal-Import einer einzelnen Veranstaltung
Sowohl bei dem anonymen Vorschlag als auch einem angemeldeten Nutzer kann bei einer leeren Veranstaltungsmaske über ein iCal-Link Daten importiert werden. Die Informationen aus der iCal-Datei werden vorausgefüllt, so dass nur noch die fehlenden Informationen händisch eingegeben werden müssen.

Der Link zu der iCal-Datei wird in der Veranstaltung gespeichert, so dass später Aktualisierungen eingeladen und übernommen werden können.

# Manuelle Eingabe einer Veranstaltung als angemeldeter Nutzer
Es gibt ein paar Wege, um neue Veranstaltungen einzutragen, wenn der Nutzer mit einem Konto angemeldet ist:
# Leere Veranstaltung, in der alle Informationen eingegeben bzw. zugeordnet werden müssen.
# Über Vorlagen, in denen Teile der Informationen bereits ausgefüllt werden.
# Über Organisation: Über die Verwaltungsseite eines Vereins kann eine Veranstaltung angelegt werden, die direkt der Organisation zugeordnet ist.
# Über Ort: Ähnlich zu über Organisation.

Und verschiedene Kombinationen, da Vorlagen auch Organisationen zugeordnet werden können. Damit lassen sich neue Lernabende oder Bälle über eigene Vorlagen einer Organisation vorausgefüllt anlegen.

# Manueller anonyme Vorschlag
Über eine Vorschlagsseite wird der Nutzer in 6 Schritten wesentliche Informationen zu einer Veranstaltung abgefragt.

Der Vorschlag wird erst weitergeleitet, wenn der anonyme Besucher zumindest eine funktionierende E-Mail-Address hinterlegt und verifiziert hat. Über die E-Mail erhält der Nutzer zwei Links: Eine zur Verifizierung, eine für Änderungen.
Nach Verifizierung wird die E-Mail-Adresse selbst gelöscht, da sie nicht mehr benötigt wird. Der zweite Link zur anonymen Änderung bleibt bis zur Veranstaltung gültig. Mit diesem Link kann der anonyme Nutzer später Änderungen an der Veranstaltung vornehmen. Einzelne Änderungen müssen genehmigt werden, um zu vermeiden, dass hierüber Spam-Links in Beschreibungstexte ungeprüft landen.