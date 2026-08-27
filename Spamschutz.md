# Spam- und Bot-Schutz

Zwei öffentlich erreichbare Formulare stehen ganz ohne Benutzerkonto offen: der [anonyme Veranstaltungsvorschlag](Veranstaltungsimport#anonymer-vorschlag) und die Selbst-[Registrierung](Konto#registrierung-vs-einladung). Beide sind deshalb bewusst mit mehreren, unabhängig voneinander wirkenden Schutzschichten abgesichert, statt sich auf eine einzelne Hürde zu verlassen. Keine dieser Schichten allein wäre ausreichend – zusammen ergeben sie ein Sicherheitsnetz, bei dem ein Bot mehrere unterschiedliche Mechanismen gleichzeitig überwinden müsste.

## Die Schichten im Überblick

| Schicht | Wirkt gegen | Für Menschen spürbar? |
|---|---|---|
| [Honeypot-Feld](#honeypot-feld) | einfache Formular-Bots, die alle Felder ausfüllen | nein |
| [Formular-Token mit Mindestverweildauer](#formular-token-mit-mindestverweildauer) | Skripte, die ein Formular sofort automatisiert absenden | nein (leichte Wartezeit) |
| [Ein aktiver Vorgang pro Besucher](#ein-aktiver-vorgang-pro-besucher) | massenhaftes paralleles Absenden von derselben Quelle | nein, außer bei echtem Mehrfachversuch |
| [Rate-Limits](#rate-limits) | wiederholte Versuche in kurzer Zeit | nein, außer bei echtem Mehrfachversuch |
| [E-Mail-Versandbremse](#e-mail-versandbremse) | massenhaftes Auslösen von Verifizierungs-E-Mails | nein |
| [Pflicht-Verifizierung](#pflicht-verifizierung) | vollautomatische Bots ohne Zugriff auf ein echtes Postfach | ja, ein Klick |
| [CAPTCHA](#captcha-optional-standardmäßig-aus) | fortgeschrittene Bots | ja, wenn aktiviert |
| [Admin-Freigabe](#admin-freigabe-nur-registrierung) | alles, was die automatischen Schichten durchdringt | nein, für die antragstellende Person |

## Honeypot-Feld

Jedes öffentliche Formular (Veranstaltungsvorschlag, Registrierung, Pinnwand, Kontakt, Ticketbörse) enthält dasselbe unsichtbare Zusatzfeld. Menschen sehen und befüllen es nie, da es per CSS ausgeblendet ist; ein Bot, der automatisiert alle Formularfelder ausfüllt, trägt dort typischerweise etwas ein und verrät sich damit. Wird das Feld befüllt, wird die Einsendung stillschweigend verworfen – die Seite zeigt trotzdem eine „Erfolg"-Bestätigung an, damit ein Bot nicht merkt, dass er erkannt wurde, und nicht sofort eine Umgehung ausprobiert.

> ⚠️ **Hinweis**: In seltenen Fällen kann auch ein Browser-Plugin zum automatischen Ausfüllen von Kontaktfeldern (z. B. ein Passwortmanager mit „Formular ausfüllen"-Funktion) das Honeypot-Feld unabsichtlich mitbefüllen, obwohl eine echte Person das Formular ausfüllt. Da die Einsendung in diesem Fall ebenfalls stillschweigend verworfen wird, bleibt sie ohne sichtbare Fehlermeldung erfolglos. Wer trotz augenscheinlich korrekt ausgefülltem Formular keine Verifizierungs-E-Mail erhält, sollte es einmal mit deaktiviertem Autofill-Plugin erneut versuchen.

## Formular-Token mit Mindestverweildauer

Beim Laden des Formulars wird ein einmaliger, serverseitig gespeicherter Token ausgegeben und als verstecktes Feld eingebettet. Beim Absenden wird geprüft:

* **Existiert der Token überhaupt** und wurde er nicht schon einmal verwendet? (jeder Token ist nur einmal gültig)
* **Ist seit dem Laden des Formulars eine Mindestzeit vergangen** (standardmäßig 3 Sekunden)? Ein Skript, das ein Formular ohne jede Verzögerung absendet, fällt hier auf – ein Mensch braucht allein zum Ausfüllen der Felder länger
* **Ist der Token nicht zu alt** (standardmäßig 5 Minuten)? Verhindert, dass ein einmal abgegriffener Token beliebig lange später wiederverwendet wird

Die Anzahl gleichzeitig ausstehender Tokens ist serverseitig gedeckelt (Standard 500), damit ein Bot nicht durch bloßes massenhaftes Laden der Formularseite den Arbeitsspeicher des Servers füllen kann.

## Ein aktiver Vorgang pro Besucher

Pro Kombination aus IP-Adresse und Browser-Kennung (User-Agent) ist immer nur **eine unverifizierte Einsendung** gleichzeitig erlaubt. Wer bereits einen Veranstaltungsvorschlag oder eine Registrierung eingereicht hat, deren Verifizierung noch aussteht, kann nicht parallel weitere einreichen, bis diese verifiziert wurde oder abgelaufen ist. Das bremst ein Skript aus, das versucht, in kurzer Zeit viele Einsendungen von derselben Quelle abzusetzen.

## Rate-Limits

Zusätzlich zu der oben genannten Ein-Vorgang-Regel gibt es klassische Zeitfenster-Limits pro IP-Adresse, unabhängig für unterschiedliche Formulartypen:

* **Registrierung, Magic-Link-Anmeldung, Verifizierung**: standardmäßig 10 Anfragen pro 10 Minuten
* **Veranstaltungsvorschlag, Pinnwand & Co.**: standardmäßig 10 Anfragen pro 10 Minuten
* **Ausprobieren eines iCal-Links** im Vorschlagsformular (Vorausfüllen aus einem Feed): eigenes, engeres Limit, da hier zusätzlich eine externe URL abgerufen wird

Diese Limits kommen zu den allgemeinen, in nginx konfigurierten Rate- und Verbindungslimits hinzu (siehe [Administration](Administration#nginx-als-reverse-proxy)) sowie zum Login-Limit für Passwort-Anmeldungen (standardmäßig 5 Versuche pro Minute), das zusätzlich über fail2ban bei wiederholten Fehlversuchen die IP-Adresse zeitweise sperrt.

## E-Mail-Versandbremse

Sowohl der Veranstaltungsvorschlag als auch die Registrierung lösen eine Verifizierungs-E-Mail aus. Damit eine Welle automatisierter Einsendungen nicht dazu missbraucht werden kann, den Server als Massen-Mailversender zu instrumentalisieren oder das Kontingent des Mailservers zu erschöpfen, wird die Rate ausgehender Verifizierungs-Mails serverweit in einem gleitenden Zeitfenster gezählt. Wird ein weicher Schwellwert überschritten, werden Formularseiten etwas langsamer ausgeliefert; wird ein harter Schwellwert überschritten, werden neue Einsendungen vorübergehend mit einer Lastbegrenzungs-Meldung abgewiesen, bis sich die Rate wieder beruhigt hat.

## Pflicht-Verifizierung

Sowohl ein Veranstaltungsvorschlag als auch eine Registrierung werden erst weitergeleitet bzw. angelegt, wenn die angegebene E-Mail-Adresse (oder wahlweise der Telegram-Kontakt) durch Klick auf einen zugesandten Link bestätigt wurde. Das ist die wirksamste Hürde gegen vollautomatisierte Bots: Sie benötigt Zugriff auf ein tatsächlich existierendes, erreichbares Postfach oder einen echten Telegram-Account – etwas, das sich nicht rein serverseitig fälschen lässt. Die Adresse selbst muss dabei keine „echte", im Alltag genutzte Adresse sein; Wegwerf-Adressen sind ausdrücklich erlaubt.

## CAPTCHA (optional, standardmäßig aus)

Zusätzlich lässt sich ein CAPTCHA (Cloudflare Turnstile) aktivieren – aktuell nur für den Veranstaltungsvorschlag vorgesehen, nicht für die Registrierung. Es ist **bewusst standardmäßig deaktiviert**: In der Praxis führte ein aktiviertes CAPTCHA zu falsch-positiven Blockaden legitimer Besucher, während die übrigen, oben beschriebenen Schichten (insbesondere Honeypot und Pflicht-Verifizierung) den Spam bereits wirksam eindämmen. CAPTCHA bleibt als Option für Betreiber erhalten, die zusätzlich zu den Standardschichten eine weitere, für Menschen sichtbare Hürde wünschen, wird aber nicht generell empfohlen.

## Admin-Freigabe (nur Registrierung)

Ein Veranstaltungsvorschlag wird nach der Verifizierung direkt zur Prüfung an die Administratoren übergeben. Eine Selbst-Registrierung durchläuft zusätzlich eine explizite Freigabe: Ein Administrator sieht die Anfrage erst nach erfolgter E-Mail-/Telegram-Verifizierung und muss sie manuell genehmigen, bevor überhaupt ein Einrichtungslink für das neue Konto verschickt wird (siehe [Registrierung vs. Einladung](Konto#registrierung-vs-einladung)). Diese letzte, menschliche Prüfung fängt alles ab, was die automatisierten Schichten davor durchdringen sollte.

---

**Fehler gefunden?** Melde es auf [GitHub](https://github.com/ademant/dansal/issues)
