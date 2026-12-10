# Datenschutzvorfall (Datenpanne)

Diese Seite ist der Reaktionsplan ("Runbook") für den Fall, dass personenbezogene Daten einer dansal-Instanz unbefugt offengelegt, verloren oder verändert wurden – etwa durch einen kompromittierten Administrator-Zugang, eine fehlgeleitete E-Mail, eine abgezogene Datenbankkopie oder einen erfolgreichen Angriff auf den Server. Die DSGVO verlangt in solchen Fällen zwei Dinge mit harter Frist:

* **Art. 33**: Meldung an die zuständige Aufsichtsbehörde binnen **72 Stunden**, nachdem der Verantwortliche Kenntnis vom Vorfall erlangt hat.
* **Art. 34**: Benachrichtigung der betroffenen Personen selbst, wenn der Vorfall ein hohes Risiko für sie darstellt.

Ohne einen vorher festgelegten Ablauf geht die Zeit in der ersten Stunde für Zuständigkeitsfragen verloren, nicht für die eigentliche Reaktion. Diese Seite legt deshalb vorher fest, wer was tut.

> ⚠️ **Zwei Abschnitte dieser Seite sind Platzhalter** und müssen von der Betreiberin/dem Betreiber der jeweiligen Instanz ausgefüllt werden, bevor dieser Plan im Ernstfall tatsächlich funktioniert: [Zuständige Aufsichtsbehörde](#zuständige-aufsichtsbehörde) und [Rollen und Kontaktwege](#rollen-und-kontaktwege). Beides hängt vom Sitzland der Betreiberin/des Betreibers bzw. von der tatsächlichen Teamgröße ab und kann nicht allgemein für "dansal" vorgegeben werden.

## Ablauf im Überblick

| Phase | Ziel | Zeitrahmen |
|---|---|---|
| [1. Erkennung](#1-erkennung) | Vorfall bemerken und als solchen einordnen | — |
| [2. Erste Stunde](#2-erste-stunde-eindämmung) | Weiteren Schaden verhindern, Beweise sichern | so schnell wie möglich |
| [3. Bewertung](#3-bewertung-welche-daten-sind-betroffen) | Betroffene Datenkategorien und Risiko einschätzen | innerhalb der ersten 24 h |
| [4. Meldung](#4-meldung) | Aufsichtsbehörde (immer) und Betroffene (bei hohem Risiko) informieren | binnen 72 h (Art. 33) |
| [5. Dokumentation](#5-dokumentation-vorfallsregister) | Vorfall im Register festhalten | laufend |
| [6. Rollen und Kontaktwege](#6-rollen-und-kontaktwege) | Wer entscheidet, wer schreibt, wer spricht | vorher festgelegt |

## 1. Erkennung

Ein melde­pflichtiger Vorfall ist nicht nur ein erfolgreicher Einbruch von außen. Dazu zählen auch:

* ein **kompromittierter Admin- oder Webmin-Zugang** (z. B. durch Phishing oder ein wiederverwendetes Passwort)
* eine **fehlgeleitete E-Mail** mit personenbezogenen Inhalten (z. B. ein Backup-Export an die falsche Adresse)
* eine **abgezogene Kopie** von `calendar.db` oder `web.db` (z. B. ein ungesichertes Backup, siehe [Administration](Administration))
* ein **ausgenutzter Software-Fehler**, der Daten anderer Nutzer offenlegt (z. B. eine fehlende Zugriffsprüfung)

Mögliche Alarmquellen, auf die zu achten ist:

* **fail2ban**-Sperren in ungewöhnlicher Häufung (`deploy/fail2ban/`) – kann ein laufender Brute-Force- oder Scan-Versuch sein
* Ausfallmeldungen der **Heartbeat-Prüfung** (`cmd/dansal/heartbeat.go`) für E-Mail/Telegram/Matrix – ein unerwarteter Ausfall kann auch auf eine Kompromittierung der Zugangsdaten hindeuten, nicht nur auf eine Fehlkonfiguration
* eingehende **Meldungen über die Kontaktadresse** der Instanz (siehe [Melde- und Kontaktweg](https://github.com/ademant/dansal/issues/1478)) – auch eine Meldung von außen ("ich finde meine Daten woanders wieder") zählt als Erkennung
* ungewöhnliche Einträge in den Server-Logs, solange sie noch nicht durch die reguläre Aufbewahrungsfrist (30 Tage, siehe [Administration](Administration)) gelöscht sind

## 2. Erste Stunde: Eindämmung

Ziel ist, weiteren Schaden zu verhindern und Beweise zu sichern, **bevor** aufgeräumt wird. Checkliste, nicht notwendigerweise in dieser Reihenfolge – was zuerst dran ist, hängt vom konkreten Vorfall ab:

- [ ] **Logs sichern**, bevor sie rotieren oder verfallen (journald: 30 Tage, nginx: 30 Tage, siehe [Administration](Administration)):
  ```bash
  journalctl -u 'dansal@<instanz>' -u 'dansal-web@<instanz>' --since "-7 days" > vorfall-journal.log
  cp /var/log/nginx/<domain>.access.log vorfall-nginx-access.log
  ```
- [ ] **Betroffene Zugangsdaten rotieren.** Bei kompromittiertem Admin-Account: Passwort ändern, alle Sessions des Accounts beenden:
  ```bash
  dansal_admin list-sessions --email admin@example.com
  dansal_admin revoke-session --id <id>   # für jede aktive Session
  dansal_admin set-password --email admin@example.com --password <neues-passwort>
  ```
- [ ] Bei kompromittiertem **Webmin-mTLS-Zertifikat**: Zertifikat sperren (`dansal_admin mtls-revoke --email <adresse>`).
- [ ] Bei einer **laufenden Angriffsquelle** (einzelne IP oder kleine Gruppe): sofort sperren, auch über die reguläre fail2ban-Schwelle hinaus:
  ```bash
  fail2ban-client set dansal banip <IP>
  fail2ban-client set dansal-web banip <IP>
  ```
  Bei breiterem/verteiltem Zugriff ggf. den betroffenen Dienst kurzzeitig über nginx (`deny`-Regel) oder durch Stoppen des systemd-Dienstes vollständig vom Netz nehmen – das ist der letzte Schritt, nicht der erste, da er auch legitime Nutzer trifft.
- [ ] **Nicht vorzeitig aufräumen**: keine Logs löschen, keine betroffenen Datenbankzeilen ändern, bevor Abschnitt 3 (Bewertung) abgeschlossen ist – sonst gehen Beweise verloren, die für die Meldung nach Art. 33(3) gebraucht werden.

## 3. Bewertung: welche Daten sind betroffen?

Welche Datenkategorien betroffen sind, bestimmt sowohl die Meldepflicht als auch deren Dringlichkeit. Die vollständige Inventarliste mit Aufbewahrungsstatus steht in [`COMPLIANCE_AUDIT.md` §2](https://github.com/ademant/dansal/blob/main/docs/audits/COMPLIANCE_AUDIT.md#2-personal-data-inventory) im Hauptrepository – diese Seite wiederholt sie nicht, sondern verweist darauf. Grobe Risikoeinordnung:

| Betroffene Kategorie (Beispiele) | Risiko |
|---|---|
| Passwort-Hashes, TOTP-Seeds, API-Key-Werte, Sitzungs-Tokens | hoch – auch wenn Hashes/Secrets betroffen sind, zählt bereits der Zugriff darauf |
| E-Mail-Adressen (Konten, Pinnwand, Vorschläge, Buchungen) | mittel bis hoch, je nach Menge und ob mit Klarnamen verknüpft |
| Freitext mit möglichen Namen (Notizen zu Orten/Organisationen, Pinnwand-Nachrichten) | mittel, Einzelfallprüfung |
| Aggregierte/anonymisierte Daten (z. B. gehashte IPs aus Logs) | gering |

Fragen, die für die Meldung (Abschnitt 4) beantwortet sein müssen:

* Welche Tabellen/Spalten waren betroffen, wie viele Datensätze (ungefähr reicht für die Erstmeldung)?
* Wie lange war der Zugriff möglich (Zeitfenster), und ist er jetzt sicher beendet?
* Ist eine Verschlüsselung/Pseudonymisierung wirksam geblieben (z. B. Passwort-Hashes, siehe [COMPLIANCE_AUDIT.md §2.4](https://github.com/ademant/dansal/blob/main/docs/audits/COMPLIANCE_AUDIT.md#24-authentication-quality-good-by-default))?
* Sind Minderjährige oder sonst besonders schutzwürdige Personen betroffen?

## 4. Meldung

### Zuständige Aufsichtsbehörde

> ⚠️ **Platzhalter – von der Betreiberin/dem Betreiber auszufüllen.** Welche Behörde zuständig ist, richtet sich nach dem Sitzland der verantwortlichen Stelle (nicht nach dem Standort des Servers).

* **Zuständige Behörde:** _[AUSFÜLLEN, z. B. für Deutschland die Landesdatenschutzbehörde des Bundeslands, in dem die verantwortliche Stelle sitzt]_
* **Meldeweg/Formular:** _[AUSFÜLLEN – die meisten Behörden bieten ein Online-Meldeformular]_
* **Zuständiges Mitgliedsland bei Betrieb aus mehreren Ländern:** _[AUSFÜLLEN, falls zutreffend – Stichwort "federführende Aufsichtsbehörde" bei grenzüberschreitender Verarbeitung]_

### Inhalt der Meldung (Art. 33(3))

Die Meldung an die Behörde muss mindestens enthalten:

1. Art der Verletzung
2. Kategorien und ungefähre Anzahl betroffener Personen und Datensätze (siehe Abschnitt 3)
3. Name und Kontaktdaten der/des Verantwortlichen (bzw. des Datenschutzbeauftragten, falls vorhanden)
4. Wahrscheinliche Folgen der Verletzung
5. Ergriffene oder vorgeschlagene Maßnahmen zur Behebung und Schadensbegrenzung

Ist binnen 72 h noch nicht alles bekannt, lässt sich die Meldung **gestaffelt** nachreichen (Art. 33(4)) – eine fristgerechte Teilmeldung mit den bis dahin bekannten Punkten ist besser als eine verspätete vollständige.

### Benachrichtigung der Betroffenen (Art. 34)

Nur erforderlich, wenn der Vorfall ein **hohes Risiko** für die Betroffenen darstellt (z. B. Passwort-Klartext, umfangreiche E-Mail-Listen mit Kontext). Die Benachrichtigung muss in klarer, einfacher Sprache erfolgen und mindestens Punkte 1, 3 und 4 oben sowie eine Empfehlung enthalten, was Betroffene selbst tun sollten (z. B. Passwort ändern).

> ⚠️ **Platzhalter.** Noch kein Text-Template hinterlegt – bei Bedarf hier ein Entwurf für eine Benachrichtigungs-E-Mail ergänzen, sobald ein konkreter Vorfall das nötig macht oder präventiv gewünscht ist.

## 5. Dokumentation: Vorfallsregister

Art. 33(5) verlangt, dass jede Datenschutzverletzung dokumentiert wird – unabhängig davon, ob sie tatsächlich meldepflichtig war. Eine einfache, datierte Logdatei reicht aus; pro Eintrag mindestens:

* Datum/Uhrzeit der Entdeckung und (soweit bekannt) des eigentlichen Vorfalls
* Kurzbeschreibung, betroffene Datenkategorien, ungefähre Anzahl Betroffener
* Ergriffene Maßnahmen (Abschnitt 2)
* Ob und wann an die Aufsichtsbehörde bzw. Betroffene gemeldet wurde
* Wer den Vorfall bearbeitet hat

> ⚠️ **Wichtig: Das Vorfallsregister gehört nicht in dieses (öffentliche) Wiki oder ins öffentliche Repository.** Es enthält im Zweifel sensible Details zu echten Vorfällen. Es sollte außerhalb der Versionskontrolle geführt werden – z. B. als Datei auf dem Server selbst (außerhalb der von außen erreichbaren Verzeichnisse) oder in einem privaten Dokument der Betreiberin/des Betreibers.

## 6. Rollen und Kontaktwege

> ⚠️ **Platzhalter – von der Betreiberin/dem Betreiber auszufüllen.** Wie viele Personen das betrifft, hängt von der tatsächlichen Teamgröße der Instanz ab; bei einer Einzelperson vereinfacht sich die Tabelle entsprechend.

| Rolle | Person | Aufgabe |
|---|---|---|
| Entscheidung | _[AUSFÜLLEN]_ | entscheidet über Einstufung, Meldepflicht und Zeitpunkt |
| Technische Bearbeitung | _[AUSFÜLLEN]_ | führt Abschnitt 2 (Eindämmung) und Abschnitt 3 (Bewertung) durch |
| Meldung/Kommunikation | _[AUSFÜLLEN]_ | verfasst Meldung an Behörde und ggf. Benachrichtigung an Betroffene |

**Ausweich-Kontaktwege**, falls der übliche Kanal selbst betroffen oder nicht erreichbar ist (siehe die drei von `heartbeat.go` überwachten Kanäle): E-Mail, Telegram, Matrix – mindestens ein alternativer Kanal sollte unabhängig vom primären erreichbar bleiben, falls z. B. der Mailserver selbst Teil des Vorfalls ist.

## Verwandte Themen

* [`COMPLIANCE_AUDIT.md`](https://github.com/ademant/dansal/blob/main/docs/audits/COMPLIANCE_AUDIT.md) im Hauptrepository – vollständige Bestandsaufnahme aller personenbezogenen Daten und deren Aufbewahrung
* [Administration](Administration) – Log-Aufbewahrung, fail2ban, mTLS
* [Spamschutz](Spamschutz) – die vorbeugenden Schutzschichten, die einen Vorfall von vornherein unwahrscheinlicher machen
