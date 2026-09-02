# Konto & Anmeldung

Diese Seite beschreibt, welche Anmeldemethoden ein dansal-Konto unterstützt und wie sich ein neues Konto einrichten lässt. Für die Berechtigungen der einzelnen Rollen (admin/publisher/user) siehe die Tabelle „Rollenübersicht" auf der [Startseite](Home).

## Anmeldemethoden im Überblick

Ein Konto ist nicht auf eine einzige Anmeldemethode festgelegt: Beim Einrichten wird eine bevorzugte Methode gewählt, weitere lassen sich jederzeit in den Profileinstellungen ergänzen (z. B. mit Passkey starten und später zusätzlich ein Passwort als Backup hinterlegen).

| Methode | Kurz | Eigenständiger Login? |
|---|---|---|
| [Passwort](#passwort) | E-Mail/Anzeigename + Passwort | ✅ |
| [Passkey](#passkey-webauthn) | Gerätegebundener kryptografischer Schlüssel, oft per Fingerabdruck/Face-ID entsperrt | ✅ |
| [Magic Link](#magic-link-e-mail-telegram-matrix) | Einmal-Link per E-Mail, Telegram oder Matrix | ✅ |
| [TOTP](#totp-zweiter-faktor) | Code aus einer Authenticator-App | nur als 2. Faktor zum Passwort |

### Passwort

Die klassische Anmeldung mit E-Mail-Adresse (oder Anzeigename) und Passwort.

**Vorteile**
* vertraut, funktioniert auf jedem Gerät ohne Vorbereitung
* keine Abhängigkeit vom ursprünglichen Gerät — Login von überall mit dem richtigen Passwort

**Nachteile**
* kann erraten, wiederverwendet oder durch Phishing abgegriffen werden
* Sicherheit hängt vollständig davon ab, ein starkes, einzigartiges Passwort zu wählen (Passwortmanager empfohlen)
* ohne zusätzliches [TOTP](#totp-zweiter-faktor) kein zweiter Schutzfaktor

### Passkey (WebAuthn)

Ein Passkey wird sicher auf dem Gerät gespeichert und beim Anmelden per Fingerabdruck, Gesichtserkennung oder Geräte-PIN freigegeben. dansal sieht dabei nie die biometrischen Daten selbst, sondern nur den daraus abgeleiteten kryptografischen Schlüssel.

**Vorteile**
* kein Passwort zu merken oder zu verlieren
* phishing-resistent, da der Schlüssel fest an die Domain gebunden ist und auf einer gefälschten Seite nicht funktioniert
* einzige Methode, mit der ein Konto komplett ohne E-Mail-Adresse und ohne Anzeigename nutzbar ist

**Nachteile**
* an das Gerät gebunden, auf dem er erstellt wurde — für ein zweites Gerät muss dort ein eigener Passkey angelegt werden
* auf manchen mobilen Browsern (z. B. DuckDuckGo unter Android) aktuell nicht zuverlässig unterstützt
* geht das einzige Gerät verloren oder ist defekt, ohne dass eine zweite Anmeldemethode hinterlegt wurde, ist der Kontozugriff weg (Wiederherstellung dann nur noch über einen Administrator, siehe unten)

### Magic Link (E-Mail, Telegram, Matrix)

Ein einmaliger Anmeldelink wird an eine verifizierte E-Mail-Adresse, einen Telegram- oder einen Matrix-Account geschickt. Der Link ist 15 Minuten gültig und nach einmaliger Nutzung verbraucht.

**Vorteile**
* kein Passwort nötig
* funktioniert auf jedem Gerät, solange Zugriff auf den verknüpften Kanal besteht
* praktischer Notfallweg: verliert jemand alle anderen Anmeldemöglichkeiten, kann ein Administrator einen neuen Magic Link ausstellen, mit dem sich das Konto zurückholen und neu absichern lässt

**Nachteile**
* im Moment des Logins wird tatsächlicher Zugriff auf Postfach/Messenger benötigt — bei Verzögerung (Link liegt z. B. im Spamordner) muss ein neuer Link angefordert werden
* wer Zugriff auf den verknüpften E-Mail- oder Messenger-Account hat, kann sich damit auch bei dansal anmelden — die Sicherheit des dansal-Kontos ist an die Sicherheit dieses externen Kontos gekoppelt

### TOTP (zweiter Faktor)

Eine Authenticator-App erzeugt zeitbasierte Einmalcodes, die zusätzlich zum Passwort abgefragt werden.

**Vorteile**
* erhöht die Sicherheit eines Passwort-Logins deutlich, auch wenn das Passwort einmal geleakt sein sollte
* funktioniert offline mit jeder Standard-Authenticator-App

**Nachteile**
* kein eigenständiger Anmeldeweg, sondern nur in Kombination mit einem Passwort nutzbar
* geht das Gerät mit der Authenticator-App verloren, hilft nur ein Reset über einen Administrator (Magic Link)

### Zusätzlich: Client-Zertifikat (mTLS) für Webmin

Die separate Admin-Oberfläche **Webmin** kann ausschließlich per mTLS-Client-Zertifikat genutzt werden – unabhängig von den oben genannten Methoden für normale Konten. Details zur Einrichtung siehe [Administration](Administration).

**Vorteile**
* sehr widerstandsfähig gegen Phishing und Passwortdiebstahl, da ohne gültiges Zertifikat technisch kein Zugriff möglich ist
* kein Passwort nötig für den Zugriff auf die sicherheitskritische Admin-Oberfläche

**Nachteile**
* nur für Webmin gedacht, kein Ersatz für die normale Kontoanmeldung
* ein Administrator muss das Zertifikat manuell ausstellen und sicher (z. B. per verschlüsselter `.p12`-Datei) an die Person übergeben
* Geräteverlust erfordert einen manuellen Widerruf und eine Neuausstellung durch einen Administrator
* Verwaltung deutlich aufwändiger als bei anderen Methoden

## Registrierung vs. Einladung

Ein neues Konto entsteht auf einem von zwei grundsätzlich verschiedenen Wegen. Der Unterschied liegt darin, **wer den Vorgang anstößt** und ob dabei ein Administrator zustimmen muss:

| | Registrierung (Selbstbewerbung) | Einladung |
|---|---|---|
| **Wer startet?** | die neue Person selbst | ein bereits bestehendes Mitglied (oder ein Administrator) |
| **Admin-Freigabe nötig?** | ✅ ja | ❌ nein |
| **Dauer** | Stunden bis Tage | Minuten |
| **Gültigkeit des Links** | 72 Stunden zur E-Mail-Bestätigung, danach 48 Stunden für den Einrichtungslink | ca. 15 Minuten (QR-Code/Link) |
| **Rolle danach** | vom Administrator frei wählbar bei der Freigabe | automatisch `user` (kann danach von einem Admin angepasst werden) |
| **Typischer Einsatz** | fremde Person ohne persönlichen Kontakt zu bestehenden Mitgliedern | jemand, der bereits vor Ort ist oder einem Mitglied bekannt ist (z. B. beim Tanzabend direkt QR-Code zeigen) |

### Registrierung: der Weg über die Warteschlange

Eine Registrierung ist für Personen gedacht, die (noch) kein bestehendes Mitglied persönlich kennen, das für sie bürgen könnte. Sie meldet sich selbst über die öffentliche Registrierungsseite an und wartet auf Prüfung. Da dieses Formular ganz ohne bestehendes Konto erreichbar ist, ist es mehrschichtig gegen automatisierten Missbrauch abgesichert – siehe [Spamschutz](Spamschutz):

1. Registrierungsformular ausfüllen — entweder **einer bestehenden Organisation beitreten** oder **eine neue Organisation vorschlagen** (diese wird erst bei Genehmigung tatsächlich angelegt)
2. E-Mail-Adresse (oder Telegram) verifizieren — Link ist 72 Stunden gültig
3. Ein Administrator prüft die Anfrage im Dashboard und genehmigt oder lehnt sie ab
4. Nach Genehmigung erhält die Person einen Einrichtungslink (48 Stunden gültig, vom Administrator bei Bedarf erneut versendbar) und richtet ihr Konto damit selbst ein

Dieser Einrichtungslink am Ende der Registrierung ist technisch derselbe Mechanismus wie eine direkte Einladung — der Unterschied ist also nicht das Endstück, sondern die vorausgehende Warteschlange samt Admin-Prüfung.

### Einladung: der direkte Weg

Eine Einladung überspringt die Warteschlange komplett, weil ein bestehendes Mitglied (oder ein Administrator) für die neue Person bereits bürgt:

1. Ein Mitglied öffnet die Nutzerverwaltung und erstellt eine Einladung für seine Organisation
2. Ein QR-Code bzw. Link erscheint, gültig für ca. 15 Minuten, und wird direkt gezeigt oder per Messenger geteilt
3. Die neue Person öffnet den Link, wählt ihre Anmeldemethode und ist danach sofort eingeloggt — ohne E-Mail-Bestätigung, ohne Admin-Freigabe

Anzeigename und E-Mail-Adresse sind bei diesem Weg optional. In Kombination mit einem Passkey lässt sich so ein vollständig anonymes Konto einrichten, das nur über das Gerät zugänglich ist, auf dem der Passkey erstellt wurde — praktisch, aber mit dem Risiko, dass ohne zweite Anmeldemethode auf einem weiteren Gerät der Zugriff bei Geräteverlust verloren geht.

---

**Fehler gefunden?** Melde es auf [GitHub](https://github.com/ademant/dansal/issues)
