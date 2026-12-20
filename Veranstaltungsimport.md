Veranstaltungen können über verschiedene Pfade in die Datenbank gelangen:
* regelmäßig über einen iCal-/JSON-Feed
* von einem Fediverse-Konto (z. B. einer Mobilizon-Gruppe oder einer Gancio-Instanz), das Veranstaltungen veröffentlicht
* einmalig über einen iCal-Link für eine einzelne Veranstaltung
* direkter Push über die REST-API, z. B. durch ein WordPress-Plugin
* manuelle Eingabe durch einen angemeldeten Nutzer
* anonymer Vorschlag einer einzelnen Veranstaltung ohne Benutzerkonto
* anonymer Vorschlag eines ganzen neuen Feeds ohne Benutzerkonto

Die ersten beiden Methoden sind für Veranstalter gedacht, die bereits eine eigene Website mit Terminverwaltung pflegen. Über iCal/JSON werden diese Termine hierher kopiert und stehen damit einem größeren Publikum zur Verfügung. Wird die Veranstaltung auf der ursprünglichen Website aktualisiert, wird die Änderung beim nächsten Import automatisch übernommen.

Kleinere Organisatoren, die keine Website mit Veranstaltungsmanagement nutzen, können ihre Termine direkt hier einpflegen und über ein iFrame auf der eigenen Seite einbetten.

Einzelne Veranstaltungen können außerdem anonym vorgeschlagen werden, ganz ohne eigene Website oder Benutzerkonto.

![](dansal_overview_import.jpg)

Der umgekehrte Weg – wie Veranstaltungen aus dansal wieder heraus- und in andere Kalender, das Fediverse oder fremde Webseiten gelangen – ist auf der Seite [Veranstaltungsexport](Veranstaltungsexport) beschrieben.

## iCal-/JSON-Feed für regelmäßige Importe

Intern als **Feed** bezeichnet, wird jeder Link verwaltet, über den regelmäßig neue Veranstaltungen veröffentlicht werden. Unterstützt werden iCal, RSS/Atom und JSON; die Verarbeitung ist weitgehend identisch, lediglich für die Zuordnung der einzelnen Felder kommen je nach Format leicht angepasste Routinen zum Einsatz. Welche Formate es im Einzelnen sind, wie ihre Felder zugeordnet werden und wo die Grenzen liegen, steht auf [Importformate](Importformate); die Felder eines Feeds in der Datenbank sind unter [Datenstruktur](Datenstruktur#ical-json-quellen-feeds) beschrieben.

Der Link führt zum Download einer Text-Datei, in der die Veranstaltungen maschinenlesbar beschrieben sind. Ein Import läuft dann so ab:

1. Download der Datei
2. Aufteilung in die einzelnen Veranstaltungen
3. Für jede Veranstaltung wird eine Datenstruktur erzeugt und mit den gelieferten Informationen gefüllt
4. Anhand des Ortsnamens wird ein bereits gespeicherter Ort gesucht (auch über hinterlegte alternative Namen/Aliase) und der Veranstaltung zugeordnet; wird keiner gefunden, wird ein neuer Ort angelegt
5. **Deduplikation** – es wird geprüft, ob diese Veranstaltung schon existiert, damit nichts doppelt importiert wird (siehe unten)
6. Informationen, die dem Feed zugeordnet sind (Organisation, Tanzstil, Tags, Vorlage) werden in die Veranstaltung eingepflegt
7. Je nach Ergebnis der Deduplikation wird eine neue Veranstaltung gespeichert, eine bestehende mit den Änderungen aus der Datei aktualisiert, oder der Eintrag zur manuellen Prüfung markiert

Alle Feeds können zeitgesteuert oder manuell neu eingelesen werden. Ein manueller Abruf läuft als Hintergrundauftrag, dessen Fortschritt die Verwaltungsseite abfragt; ein langsamer Feed blockiert so keine Anfrage. Beim manuellen Einlesen erfolgt zunächst eine Vorschau. Wird darin ein Ort im Feed nicht automatisch zugeordnet, obwohl er in der Datenbank bereits existiert, kann die Zuordnung manuell korrigiert werden – der im Feed verwendete Ortsname wird dabei als Alias am Ort gespeichert, damit künftige Importe ihn automatisch wiedererkennen.

**Herkunft sichtbar.** Eine importierte Veranstaltung nennt ihre Quelle auf der Veranstaltungsseite, in den eigenen Feeds und im Fediverse – die Arbeit des ursprünglichen Veranstalters bleibt erkennbar.

**Importfenster und Wiederholungen.** Pro Feed-Quelle legt der Betreiber fest, wie weit der Import zurück- und vorausschaut: `max_past_days` (Standard 1 Tag) und `max_future_days` (Standard 365 Tage). Ältere oder fernere Termine werden nicht übernommen. Wiederholungsregeln (RRULE) werden höchstens bis `ical_max_occurrences` Termine je Serie ausgeklappt (Standard 500 in der API-Konfiguration). Ein Termin, dessen `SEQUENCE` älter ist als die bereits importierte Fassung, wird übersprungen. Ein Bild aus `IMAGE` oder `ATTACH` wird übernommen, wenn es erreichbar ist und höchstens 10 MB groß ist.

### Deduplikation

Damit ein und dieselbe Veranstaltung nicht mehrfach angelegt wird (z. B. weil sie bei jedem Feed-Durchlauf erneut geliefert wird), wird sie stufenweise mit bereits vorhandenen Veranstaltungen abgeglichen. Sobald eine Stufe einen Treffer liefert, werden die weiteren Stufen nicht mehr geprüft:

1. **Eindeutige Kennung (UID)** – enthält der Feed-Eintrag eine eindeutige ID, wird zuerst danach gesucht
2. **URL** – sonst wird nach einer bereits importierten Veranstaltung mit exakt derselben URL gesucht
3. **Ort + Uhrzeit** – sonst, sofern der Ort erkannt wurde: dieselbe Örtlichkeit und ein Startzeitpunkt innerhalb von ±3 Stunden. Der Titel zählt dabei bewusst kaum, denn er ändert sich über die Zeit oft (z. B. von „Programm folgt" zu einer bestätigten Band-Ankündigung). Automatisch zusammengeführt wird aber nur, wenn es eindeutig dieselbe Veranstaltung ist: dieselbe Feed-Quelle, oder ein anderer Feed mit gleichem bzw. ähnlichem Titel. Eine von Hand angelegte Veranstaltung oder ein fremder Feed mit ganz anderem Titel wird neu angelegt und beide werden zur Prüfung markiert – in einem Haus mit mehreren Sälen finden durchaus verschiedene Veranstaltungen gleichzeitig statt
4. **Titel + Uhrzeit** – konnte der Ortsname nicht auf einen Ort in der Datenbank abgebildet werden (z. B. bei einer nur stadtweiten Angabe im Feed), wird stattdessen nach gleichem Titel und Startzeitpunkt innerhalb ±3 Stunden gesucht
5. **Unsichere Fälle** – treffen auch diese Stufen nicht zu, wird die Veranstaltung neu angelegt, aber gemeinsam mit einer möglichen Dublette zur manuellen Prüfung markiert

Markierte Paare löst ein Administrator auf einer Vergleichsseite auf, die beide Einträge nebeneinander zeigt: zusammenführen (mit Wahl des überlebenden Eintrags), beide behalten, Datum/Raum/Ort korrigieren oder einen löschen. Ob ein Paar noch kollidiert, entscheidet überall dieselbe Regel; eine Korrektur von Hand löst die Markierung deshalb von selbst auf.

### Freigabe vor Veröffentlichung (Review-Modus)

Je Feed-Quelle lässt sich einstellen, ob neue Veranstaltungen **sofort** (Standard) oder **erst nach Prüfung** veröffentlicht werden. Im Prüfmodus bleiben sie unveröffentlicht; die Administratoren werden einmal je Durchlauf benachrichtigt und finden sie unter „Veranstaltungen → Wartet auf Prüfung“. Eine **Ablehnung** ist dauerhaft: Spätere Importe aktualisieren die Felder, veröffentlichen die Veranstaltung aber nie wieder. Ebenso veröffentlicht ein Feed-Update keine Veranstaltung erneut, die ein Administrator von Hand zurückgezogen hat.

### Veranstaltungen, die aus der Quelle verschwinden

Nach jedem erfolgreichen Abruf vergleicht dansal die kommenden Veranstaltungen der Quelle mit dem, was der Abruf geliefert hat. Fehlt eine Veranstaltung einmal, wird das nur notiert; fehlt sie auch beim nächsten erfolgreichen Abruf, greift die Einstellung der Quelle: **markieren** (Standard; Hinweis an die Administratoren und ein Kennzeichen „nicht mehr in der Quelle“) oder **absagen** (regulär, also auch mit Ankündigung in Telegram, Fediverse und Feeds). Gelöscht wird nie, und eine von Hand bearbeitete Veranstaltung wird nur markiert.

Damit ein kaputter Feed nicht als Massenabsage gilt, wird die Prüfung übersprungen (mit Begründung im letzten Ergebnis der Quelle), wenn der Abruf nichts geliefert hat, ein Eintrag nicht importiert werden konnte oder weniger als die Hälfte des vorherigen Abrufs kam. Nicht als fehlend zählen außerdem Termine nach dem spätesten gelieferten Termin – viele Feeds zeigen nur die nächsten Wochen.

## Fediverse-Konten als Quelle

Statt eines Feeds kann auch ein Fediverse-Konto Quelle sein, das `Event`-Objekte veröffentlicht – etwa eine Mobilizon-Gruppe oder eine Gancio-Instanz. Ein Administrator trägt das Konto (`@name@server`) als Feed-Quelle vom Typ „Fediverse-Konto“ ein; der Account der zugeordneten Organisation folgt ihm daraufhin. Abgefragt wird nichts: Die `Create`-, `Update`- und `Announce`-Aktivitäten des Kontos werden beim Eintreffen wie ein Feed-Eintrag importiert – mit Deduplikation, Ortszuordnung, den Tags, der Vorlage, dem Zeitfenster und dem Review-Modus der Quelle. Ein `Delete` oder ein Entwurf zieht die Veranstaltung zurück.

Damit nichts verloren geht, was vor dem Folgen oder während einer Störung veröffentlicht wurde, liest dansal zusätzlich die Outbox des Kontos: beim Anlegen, nach bestätigtem Folgen und danach regelmäßig (standardmäßig alle 24 Stunden). Weil eine Outbox seitenweise geliefert wird, gilt ein Fehlen dort nie als Löschung.

## REST API (Push statt Pull)

Während ein Feed von dansal aus regelmäßig abgeholt wird (Pull), lässt sich derselbe Datenbestand auch umgekehrt direkt über die REST-API befüllen (Push): Ein externes System meldet neue oder geänderte Veranstaltungen aktiv an dansal, statt darauf zu warten, dass dansal die nächste Feed-Aktualisierung abruft. Das ist z. B. der Weg, den das WordPress-Plugin **wp-dansal** nutzt, um Veranstaltungen aus einer WordPress-Terminverwaltung direkt in dansal zu übernehmen.

Für diesen Weg wird ein **Publisher-Konto** benötigt – ein Dienstkonto, das per API-Schlüssel statt per Login authentifiziert wird und Veranstaltungen für eine bestimmte Organisation anlegen/bearbeiten darf (siehe Rolle „Publisher" in der [Rollenübersicht](Home#rollenübersicht)). Damit ein Plugin dieses Konto nicht von Hand eingerichtet bekommen muss:

1. Ein Administrator erstellt einen speziellen **Publisher-Einladungslink**, gebunden an eine Organisation
2. Das Plugin löst diesen Link maschinell ein und erhält dabei automatisch ein neues Dienstkonto samt API-Schlüssel zurück – ganz ohne manuelle Einrichtung eines Kontos
3. Optional kann das Plugin dabei einen eigenen öffentlichen Schlüssel mitschicken; der API-Schlüssel wird dann für dieses eine Gerät verschlüsselt zurückgegeben, statt im Klartext zu übertragen
4. Mit dem API-Schlüssel als Bearer-Token kann das Plugin anschließend eigenständig Veranstaltungen anlegen, ändern und den Schlüssel bei Bedarf selbst erneuern oder widerrufen (z. B. beim Deinstallieren des Plugins)

## iCal-Import einer einzelnen Veranstaltung

Sowohl beim anonymen Vorschlag als auch als angemeldeter Nutzer lassen sich in einer leeren Veranstaltungsmaske über einen iCal-Link Daten importieren.

### iCal-Beispiel

Hier ein Beispiel für eine iCal-Datei mit den wichtigsten Feldern, die von dansal importiert werden:

```
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//FolkClub Berlin//Balfolk Tanzabend//DE
BEGIN:VEVENT
UID:20260827-balfolk-berlin-001@folkclub.example
DTSTART:20260915T193000
DTEND:20260915T230000
SUMMARY:Balfolk Tanzabend mit Live-Musik
DESCRIPTION:Monatlicher Balfolk-Abend mit wechselnden Musikgruppen. \n\nEintritt: 12 € (ermäßigt 8 €)\nOrt:Großer Saal\n\nMehr Infos: https://folkclub-berlin.de/events/2026-09-15
LOCATION:FolkClub Berlin, Musterstraße 42, 10117 Berlin
URL:https://folkclub-berlin.de/events/2026-09-15
ORGANIZER:mailto:info@folkclub-berlin.de
STATUS:CONFIRMED
END:VEVENT
END:VCALENDAR
```

**Wichtige Felder für den Import:**
- **UID**: Eindeutige Identifikation (wird für die Deduplikation verwendet)
- **DTSTART/DTEND**: Start- und Endzeitpunkt
- **SUMMARY**: Titel der Veranstaltung
- **DESCRIPTION**: Beschreibung (kann Markdown- oder HTML-Tags enthalten)
- **LOCATION**: Ortsangabe (wird mit bestehenden Orten abgeglichen)
- **URL**: Link zur Original-Veranstaltung
- **ORGANIZER**: Kontakt-E-Mail des Veranstalters Die Angaben aus der iCal-Datei werden vorausgefüllt, sodass nur noch die fehlenden Informationen von Hand ergänzt werden müssen.

Der Link zur iCal-Datei wird in der Veranstaltung gespeichert, sodass spätere Aktualisierungen erneut eingelesen und übernommen werden können.

## Manuelle Eingabe als angemeldeter Nutzer

Für angemeldete Nutzer gibt es mehrere Wege, eine neue Veranstaltung anzulegen:

1. **Leere Veranstaltung** – alle Informationen werden von Hand eingegeben bzw. zugeordnet
2. **Über eine Vorlage** – ein Teil der Angaben ist bereits vorausgefüllt
3. **Über die Organisation** – von der Verwaltungsseite eines Vereins aus wird die Veranstaltung direkt dieser Organisation zugeordnet angelegt
4. **Über den Ort** – analog dazu von der Verwaltungsseite eines Ortes aus

Diese Wege lassen sich auch kombinieren, da eine Vorlage selbst wiederum einer Organisation zugeordnet sein kann. Damit lassen sich z. B. wiederkehrende Lernabende oder Bälle einer Organisation über eine eigene, vorausgefüllte Vorlage schnell anlegen.

## Anonymer Vorschlag

Über die Vorschlagsseite wird der Besucher in einem sechsteiligen Formular durch die wichtigsten Angaben zu einer Veranstaltung geführt (Titel/Art, Datum/Eintritt, Ort/Raum, Details, Zeitplan, Kontakt). Da dieses Formular ganz ohne Konto erreichbar ist, ist es mehrschichtig gegen automatisierten Missbrauch abgesichert – siehe [Spamschutz](Spamschutz).

Das Formular prüft Felder schon beim Ausfüllen (z. B. ergänzt es `https://` bei Webseiten), speichert den Zwischenstand im Browser und bietet an, ihn wiederherzustellen. Eine Füllstandsanzeige zeigt, wie vollständig der Vorschlag ist – dieselbe Anzeige sehen die Prüfenden in der Freigabe.

Der Vorschlag ist unmittelbar nach dem Absenden für die Administratoren sichtbar und wird sofort benachrichtigt – eine Bestätigung per Klick ist dafür keine Voraussetzung mehr. Ist auf der Instanz E-Mail-Versand eingerichtet, ist eine funktionierende Adresse trotzdem Pflicht: Der Absender erhält darüber einen Link, mit dem sich der Vorschlag jederzeit selbst einsehen oder ändern lässt; dieser Link bleibt bis zur Veranstaltung gültig.

**Neue Orte aus Vorschlägen.** Kennt dansal den angegebenen Ort nicht, legt der Vorschlag einen neuen an. Solche Orte werden bei der Freigabe markiert, und dansal bietet bestehende Orte in der Nähe oder mit ähnlichem Namen an. Wird einer davon gewählt, wird der neue Ort in ihn überführt (sein Name bleibt als Alias erhalten); sonst wird er bewusst behalten. So entstehen aus Vorschlägen keine doppelten Orte.

Erst wenn ein Administrator die Veranstaltung tatsächlich veröffentlicht, wird die hinterlegte E-Mail-Adresse sofort gelöscht – sie hat ihren Zweck (Rate-Limiting und Versand des Bearbeitungslinks) dann erfüllt. Änderungen über den Bearbeitungslink müssen dabei jeweils erneut von einem Administrator freigegeben werden, damit darüber keine ungeprüften Spam-Links in Beschreibungstexten landen können.

## Anonymer Feed-Vorschlag

Während der anonyme Vorschlag oben eine **einzelne** Veranstaltung betrifft, lässt sich auf demselben Weg – ganz ohne Benutzerkonto – auch ein **ganzer neuer Feed** vorschlagen. Der Vorschlag landet in einer eigenen Warteschlange (`pending_fetch_suggestions`, siehe [Datenstruktur](Datenstruktur)), analog zu `pending_registrations` bei der Kontoregistrierung.

**Mechanik:**
* Die angegebene Feed-URL wird beim Vorschlagen selbst schon einmal testweise abgerufen und geparst – über denselben SSRF-geschützten Abrufpfad wie der reguläre Feed-Import (siehe [Architektur](Architektur)). Ohne mindestens eine erkannte Veranstaltung wird der Vorschlag abgelehnt.
* Ortsangaben aus dem Feed werden bereits beim Vorschlagen einzeln einem bestehenden Ort zugeordnet oder mit den Angaben für einen neuen Ort versehen – diese Zuordnung wird zusammen mit dem Vorschlag gespeichert, nicht erst bei der Genehmigung entschieden.
* Wie beim Veranstaltungsvorschlag ist keine E-Mail-Bestätigung Voraussetzung dafür, dass der Vorschlag die Prüfenden erreicht (siehe [Spamschutz](Spamschutz#pflicht-verifizierung)).
* **Freigabeberechtigung**: Bei einer bestehenden Zielorganisation kann jedes ihrer aktiven Mitglieder genehmigen oder ablehnen, nicht nur ein Administrator. Wird stattdessen eine neue Organisation vorgeschlagen, kann ausschließlich ein Administrator genehmigen, da noch keine Mitgliedschaft existiert, gegen die geprüft werden könnte – derselbe admin-only-Split wie bei `new_org`-Registrierungen.
* Bei Genehmigung wird die Organisation (falls neu) samt der zuvor zugeordneten Orte angelegt, die Quelle als reguläre `fetch_sources`-Zeile gespeichert und sofort ein erster echter Abruf ausgelöst – technisch identisch zu einer manuell über `/admin/fetchurls/new` angelegten Quelle.

**Bekannter Zielkonflikt**: Sowohl auf der Bestätigungsseite als auch per E-Mail wird ein Link zur Kontoeinrichtung angeboten (derselbe [Registrierungsweg](Konto#registrierung-vs-einladung) wie sonst auch), damit die vorschlagende Person die Organisation bzw. den Feed künftig selbst verwaltet – bewusst auch bei einer *neuen* Organisation. Werden Kontoregistrierung und Feed-Vorschlag unabhängig voneinander genehmigt, können dabei zwei separate, gleichnamige Organisationen entstehen. Dieses Risiko wurde bewusst in Kauf genommen, statt den einfacheren Sofort-Registrierungsweg zugunsten eines komplexeren, verzögerten Freischaltmechanismus zu verhindern.
