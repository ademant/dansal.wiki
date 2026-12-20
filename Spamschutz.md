# Spam- und Bot-Schutz

Drei öffentlich erreichbare Formulare stehen ganz ohne Benutzerkonto offen: der [anonyme Veranstaltungsvorschlag](Veranstaltungsimport#anonymer-vorschlag), der [anonyme Feed-Vorschlag](Veranstaltungsimport#anonymer-feed-vorschlag) und die Selbst-[Registrierung](Konto#registrierung-vs-einladung). Alle drei sind deshalb bewusst mit mehreren, unabhängig voneinander wirkenden Schutzschichten abgesichert, statt sich auf eine einzelne Hürde zu verlassen. Keine dieser Schichten allein wäre ausreichend – zusammen ergeben sie ein Sicherheitsnetz, bei dem ein Bot mehrere unterschiedliche Mechanismen gleichzeitig überwinden müsste.

## Die Schichten im Überblick

| Schicht | Wirkt gegen | Für Menschen spürbar? |
|---|---|---|
| [Honeypot-Feld](#honeypot-feld) | einfache Formular-Bots, die alle Felder ausfüllen | nein |
| [Formular-Token mit Mindestverweildauer](#formular-token-mit-mindestverweildauer) | Skripte, die ein Formular sofort automatisiert absenden | nein (leichte Wartezeit) |
| [Ein aktiver Vorgang pro Besucher](#ein-aktiver-vorgang-pro-besucher) | massenhaftes paralleles Absenden von derselben Quelle | nein, außer bei echtem Mehrfachversuch |
| [Rate-Limits](#rate-limits) | wiederholte Versuche in kurzer Zeit | nein, außer bei echtem Mehrfachversuch |
| [E-Mail-Versandbremse](#e-mail-versandbremse) | massenhaftes Auslösen von Verifizierungs-E-Mails | nein |
| [Pflicht-Verifizierung](#pflicht-verifizierung) | vollautomatische Bots ohne Zugriff auf ein echtes Postfach | ja, ein Klick |
| [Admin-Freigabe](#admin-freigabe) | alles, was die automatischen Schichten durchdringt | nein, für die antragstellende Person |

## Honeypot-Feld

Jedes öffentliche Formular (Veranstaltungsvorschlag, Registrierung, Pinnwand, Kontakt, Ticketbörse) enthält dasselbe unsichtbare Zusatzfeld. Menschen sehen und befüllen es nie, da es per CSS ausgeblendet ist; ein Bot, der automatisiert alle Formularfelder ausfüllt, trägt dort typischerweise etwas ein und verrät sich damit. Wird das Feld befüllt, wird die Einsendung stillschweigend verworfen – die Seite zeigt trotzdem eine „Erfolg"-Bestätigung an, damit ein Bot nicht merkt, dass er erkannt wurde, und nicht sofort eine Umgehung ausprobiert.

> ⚠️ **Hinweis**: In seltenen Fällen kann auch ein Browser-Plugin zum automatischen Ausfüllen von Kontaktfeldern (z. B. ein Passwortmanager mit „Formular ausfüllen"-Funktion) das Honeypot-Feld unabsichtlich mitbefüllen, obwohl eine echte Person das Formular ausfüllt. Da die Einsendung in diesem Fall ebenfalls stillschweigend verworfen wird, bleibt sie ohne sichtbare Fehlermeldung erfolglos. Wer trotz augenscheinlich korrekt ausgefülltem Formular keine Verifizierungs-E-Mail erhält, sollte es einmal mit deaktiviertem Autofill-Plugin erneut versuchen.

## Formular-Token mit Mindestverweildauer

Beim Laden des Formulars wird ein einmaliger, serverseitig gespeicherter Token ausgegeben und als verstecktes Feld eingebettet. Beim Absenden wird geprüft:

* **Existiert der Token überhaupt** und wurde er nicht schon einmal verwendet? (jeder Token ist nur einmal gültig)
* **Ist seit dem Laden des Formulars eine Mindestzeit vergangen** (standardmäßig 1 Sekunde)? Ein Skript, das ein Formular ohne jede Verzögerung absendet, fällt hier auf – ein Mensch braucht allein zum Ausfüllen der Felder länger
* **Ist der Token nicht zu alt** (standardmäßig 30 Minuten)? Verhindert, dass ein einmal abgegriffener Token beliebig lange später wiederverwendet wird

Die Anzahl gleichzeitig ausstehender Tokens ist serverseitig gedeckelt (Standard 500), damit ein Bot nicht durch bloßes massenhaftes Laden der Formularseite den Arbeitsspeicher des Servers füllen kann.

## Ein aktiver Vorgang pro Besucher

Pro Kombination aus IP-Adresse und Browser-Kennung (User-Agent) ist immer nur **eine Einsendung gleichzeitig** erlaubt. Wer bereits einen Veranstaltungsvorschlag oder eine Registrierung abgeschickt hat, kann für einige Minuten (dieselbe Gültigkeitsdauer wie beim Formular-Token) keine weitere von derselben Quelle einreichen – bei einem fehlgeschlagenen Versuch entfällt die Sperre sofort wieder, sodass ein erneuter Versuch nicht blockiert wird. Das bremst ein Skript aus, das versucht, in kurzer Zeit viele Einsendungen von derselben Quelle abzusetzen.

## Rate-Limits

Zusätzlich zu der oben genannten Ein-Vorgang-Regel gibt es klassische Zeitfenster-Limits pro IP-Adresse, unabhängig für unterschiedliche Formulartypen:

* **Registrierung**: standardmäßig 3 Anfragen pro 10 Minuten
* **Magic-Link-Anmeldung und Verifizierung**: standardmäßig 10 Anfragen pro 10 Minuten
* **Veranstaltungsvorschlag**: standardmäßig 3 Einreichungen pro 10 Minuten (Vorschau: 5 pro 10 Minuten)
* **Pinnwand & Co.**: standardmäßig 10 Anfragen pro 10 Minuten
* **Ausprobieren eines iCal-Links** im Vorschlagsformular (Vorausfüllen aus einem Feed): eigenes, engeres Limit, da hier zusätzlich eine externe URL abgerufen wird
* **Feed-Vorschlag**: eigene, noch engere Limits (standardmäßig 5 Vorschau-Abrufe bzw. 3 tatsächliche Einreichungen pro 10 Minuten), da auch hier bei jedem Versuch eine externe URL abgerufen wird
* **Matrix-Raum einer Veranstaltung** anlegen lassen (erster Klick auf „Im Matrix-Chat besprechen“): höchstens 10 neue Räume pro IP-Adresse und Stunde, da jeder Klick einen Raum auf dem Homeserver erzeugt

Diese Limits kommen zu den allgemeinen, in nginx konfigurierten Rate- und Verbindungslimits hinzu (siehe [Administration](Administration#nginx-als-reverse-proxy)) sowie zum Login-Limit für Passwort-Anmeldungen (standardmäßig 5 Versuche pro Minute), das zusätzlich über fail2ban bei wiederholten Fehlversuchen die IP-Adresse zeitweise sperrt.

**Abgewiesene Absendeversuche.** Verhindern die Feldprüfungen eines Formulars das Absenden (Pflichtfeld leer, Adresse ungültig), meldet der Browser, welches Formular blockiert wurde und welche Felder mit welchem Problem (z. B. „leer“, „ungültig“), nie deren Inhalte. Der Server schreibt das ins Log; gedacht ist das, um Formulare zu finden, an denen echte Besucher scheitern, nicht als Spamabwehr.

## E-Mail-Versandbremse

Sowohl der Veranstaltungsvorschlag als auch die Registrierung lösen eine Verifizierungs-E-Mail aus. Damit eine Welle automatisierter Einsendungen nicht dazu missbraucht werden kann, den Server als Massen-Mailversender zu instrumentalisieren oder das Kontingent des Mailservers zu erschöpfen, wird die Rate ausgehender Verifizierungs-Mails serverweit in einem gleitenden Zeitfenster gezählt. Wird ein weicher Schwellwert überschritten, werden Formularseiten etwas langsamer ausgeliefert; wird ein harter Schwellwert überschritten, werden neue Einsendungen vorübergehend mit einer Lastbegrenzungs-Meldung abgewiesen, bis sich die Rate wieder beruhigt hat.

## Pflicht-Verifizierung

Die drei Formulare unterscheiden sich darin, **wann genau** die Verifizierung greift:

* **Veranstaltungsvorschlag und Feed-Vorschlag** sind bewusst *nicht* auf einen Bestätigungsklick angewiesen: Der Vorschlag landet sofort in der Prüf-Warteschlange der Administratoren (bzw. bei einem Feed-Vorschlag zusätzlich bei bereits aktiven Mitgliedern der gewählten Organisation), unabhängig davon, ob der zugesandte Link je geöffnet wird. Der Link dient stattdessen als dauerhafter Nachweis- und Bearbeitungslink für den Absender selbst. Grund für diese Lockerung: Honeypot und IP-Rate-Limit allein reichten in der Praxis bereits aus, ein zusätzlicher Bestätigungszwang brachte gegenüber echten Absendern nur unnötige Reibung.
* **Registrierung** verlangt dagegen weiterhin eine echte Bestätigung, bevor überhaupt etwas für einen Administrator sichtbar wird: Erst nach Klick auf den zugesandten Link (E-Mail oder Telegram) **und** nach Auswahl einer Anmeldemethode (Passwort oder Passkey) wird ein Administrator benachrichtigt. Das ist die wirksamste Hürde gegen vollautomatisierte Bots: Sie benötigt Zugriff auf ein tatsächlich existierendes, erreichbares Postfach oder einen echten Telegram-Account – etwas, das sich nicht rein serverseitig fälschen lässt.

Bei allen drei Formularen muss die Adresse selbst keine „echte", im Alltag genutzte Adresse sein; Wegwerf-Adressen sind ausdrücklich erlaubt.

## Admin-Freigabe

Alle drei Formulare enden in einer expliziten, menschlichen Freigabe, die alles abfängt, was die automatisierten Schichten davor durchdringen sollte:

* **Veranstaltungsvorschlag**: ein Administrator prüft und veröffentlicht die Veranstaltung erst manuell – bis dahin ist sie nicht öffentlich sichtbar.
* **Feed-Vorschlag**: ein Administrator **oder ein bereits aktives Mitglied der gewählten Organisation** genehmigt oder lehnt ab (bei einer neu vorgeschlagenen Organisation ausschließlich ein Administrator, da es noch keine Mitglieder gibt) – erst dann wird die Quelle angelegt und erstmals abgerufen.
* **Registrierung**: ein Administrator muss die Anfrage manuell genehmigen, bevor überhaupt ein Einrichtungslink für das neue Konto verschickt wird (siehe [Registrierung vs. Einladung](Konto#registrierung-vs-einladung)) – und das, wie oben beschrieben, erst nachdem die antragstellende Person Verifizierung und Onboarding abgeschlossen hat.

---

**Fehler gefunden?** Melde es auf [GitHub](https://github.com/ademant/dansal/issues)
