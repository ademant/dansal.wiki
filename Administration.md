# Administration – dansal auf eigenem Server betreiben

Diese Seite beschreibt, wie sich dansal auf einem eigenen Linux-Server mit **systemd**, **nginx** als Reverse-Proxy und dem **lokalen Standard-Mailserver (Postfix)** betreiben lässt. Sie richtet sich an alle, die eine eigene Instanz aufsetzen wollen – für konkrete Bedienschritte einer bereits laufenden Instanz siehe stattdessen deren eigene Hilfeseite (meist im Footer verlinkt).

dansal unterstützt **mehrere unabhängige Instanzen auf einem Server** (z. B. `dev`/`test`/`prod`, oder mehrere getrennte Regionen). Jede Instanz hat eigene Konfigurationsdateien, eine eigene Datenbank und eigene systemd-Dienste, läuft aber unter demselben Systembenutzer.

## Voraussetzungen

* **Linux mit systemd** (Debian/Ubuntu werden am besten unterstützt, u. a. über ein fertiges `.deb`-Paket)
* **nginx** als Reverse-Proxy für TLS-Terminierung
* **Postfix** (oder ein anderer lokaler MTA mit `sendmail`-kompatiblem Kommando) für den Versand von Verifizierungs-E-Mails – alternativ ein externer SMTP-Server
* **Go 1.27+**, nur wenn aus dem Quellcode gebaut wird (fertige `.deb`-Pakete benötigen kein Go)
* **openssl** – wird vom Installationsskript für Secrets und optionale mTLS-Zertifikate benötigt
* **certbot**, wenn TLS-Zertifikate automatisch von Let's Encrypt bezogen werden sollen

## Die vier Dienste einer Instanz

Jede Instanz besteht aus bis zu vier systemd-Diensten, alle nach dem Muster `<dienst>@<instanz>`:

| Dienst | Aufgabe | hört auf |
|---|---|---|
| `dansal@<instanz>` | REST-API und Datenhaltung | `127.0.0.1:<api-port>` |
| `dansal-web@<instanz>` | Web-Frontend, ActivityPub | `127.0.0.1:<web-port>` |
| `dansal-webmin@<instanz>` | Admin-Weboberfläche | `127.0.0.1:<webmin-port>` |
| `dansal-doc@<instanz>` | Instanz-eigene Dokumentation (dieses Wiki-Pendant) | `127.0.0.1:<doc-port>` |

Alle vier binden standardmäßig nur an `127.0.0.1` – öffentlich erreichbar werden sie erst über nginx als Reverse-Proxy (siehe unten). Ergänzend laufen mehrere systemd-**Timer** für wiederkehrende Aufgaben (Feed-Import, Backups, Wartung) – siehe [Wartung](#wartung-über-systemd-timer).

## Installation

### Systembenutzer

dansal läuft unter einem eigenen, unprivilegierten Systembenutzer `dansal` (kein Login-Shell, kein Home-Verzeichnis). Wird das `.deb`-Paket verwendet, wird dieser Benutzer automatisch beim ersten Installieren angelegt. Beim Bauen aus dem Quellcode geschieht das einmalig über:

```bash
sudo make install
```

(dieser Schritt legt außerdem die grundlegenden Verzeichnisse und den Systembenutzer an; die eigentliche Instanz wird danach separat eingerichtet, siehe unten)

### Ersteinrichtung einer Instanz

Der interaktive Installer richtet eine neue Instanz komplett ein, inklusive nginx-Konfiguration und TLS:

```bash
sudo scripts/install-instance
```

Er fragt der Reihe nach ab:

1. **Instanzname** (z. B. `prod`) – wird Teil aller Pfad- und Dienstnamen
2. **Ports** für API, Web, Webmin und Dokumentation – freie Ports werden automatisch vorgeschlagen
3. **Domains** für Web-Frontend, API, Dokumentation und optional Webmin
4. **Mail** (siehe [E-Mail-Versand](#e-mail-versand-mit-dem-lokalen-standard-mailserver) unten)
5. **Instanz-Identität** für Federation-Metadaten (Beschreibung, Betreiberkontakt) – optional
6. **mTLS** für den Webmin-Zugriff – optional, erzeugt eine eigene CA plus Client-Zertifikat
7. **certbot** – bezieht bei Bedarf gleich TLS-Zertifikate und aktiviert die nginx-Konfiguration

Am Ende sind Konfigurationsdateien geschrieben und die Dienste sind aktiviert, aber noch nicht gestartet – die generierten Dateien sollten vor dem ersten Start kurz überprüft werden:

```bash
sudo nano /etc/dansal/<instanz>/config.yaml
sudo nano /etc/dansal/<instanz>/web.yaml

sudo systemctl start dansal@<instanz> dansal-web@<instanz>
sudo systemctl start dansal-fetch@<instanz>.timer dansal-backup@<instanz>.timer
```

### Manuelle Einrichtung ohne Installationsskript

Für mehr Kontrolle über einzelne Schritte lässt sich dieselbe Einrichtung auch manuell durchführen:

```bash
# 1. Verzeichnisse anlegen, Vorlagenkonfigurationen installieren, systemd-Units aktivieren
sudo make setup-instance INSTANCE=prod

# 2. Konfigurationsdateien bearbeiten (Port, Domain, base_url, Mail, …)
sudo nano /etc/dansal/prod/config.yaml
sudo nano /etc/dansal/prod/web.yaml

# 3. Binaries bauen (als normaler Benutzer) und installieren (als root)
make build
sudo make deploy INSTANCE=prod

# 4. TLS-Zertifikat beziehen und nginx-Konfiguration ausrollen
sudo certbot certonly --nginx -d events.example.com
sudo make deploy-nginx INSTANCE=prod

# 5. Wartungs-Timer starten
sudo systemctl start dansal-fetch@prod.timer dansal-backup@prod.timer
```

### Ersten Administrator anlegen

Es gibt kein vorgegebenes Admin-Konto – der erste Administrator wird über die CLI angelegt:

```bash
/usr/lib/dansal/<instanz>/dansal_admin \
  --config /etc/dansal/<instanz>/config.yaml \
  create-user --email admin@example.com --role admin
```

Ohne `--password` kann sich der neue Administrator anschließend per Magic-Link anmelden und selbst ein Passwort setzen.

## nginx als Reverse-Proxy

dansal spricht selbst kein TLS – alle vier Dienste binden nur lokal an `127.0.0.1`. nginx übernimmt die TLS-Terminierung und leitet Anfragen an den passenden lokalen Port weiter. Für jede Instanz wird eine eigene nginx-Konfigurationsdatei automatisch aus einer mitgelieferten Vorlage erzeugt:

```bash
sudo make deploy-nginx INSTANCE=prod          # Web-Frontend + API
sudo make deploy-nginx-webmin INSTANCE=prod   # nur nötig, wenn Webmin öffentlich erreichbar sein soll
sudo make deploy-nginx-doc INSTANCE=prod      # Instanz-Dokumentation
```

Das Ergebnis landet unter `/etc/nginx/conf.d/dansal-<instanz>.conf` (bzw. `-webmin-`/`-doc-`) und enthält bereits:

* TLS-Terminierung (Zertifikatspfade aus certbot) inklusive HTTP/2 und optional HTTP/3 (QUIC)
* Reverse-Proxy von `/` auf das Web-Frontend und `/api/` auf die REST-API, auf demselben öffentlichen Domainnamen
* Rate-Limiting pro IP-Adresse (getrennte, großzügigere Limits für normale Seiten vs. Login-/Auth-Endpunkte)
* Verbindungslimits pro IP zum Schutz vor Slow-Loris-artigen Angriffen
* Eine Drosselung bekannter, robots.txt-ignorierender KI-Crawler auf ein Minimum statt sie ganz zu blockieren

Eigene Anpassungen an nginx sollten möglichst in einer separaten Datei erfolgen, da `deploy-nginx` die generierte Datei bei jedem erneuten Ausrollen überschreibt. TLS-Zertifikate selbst werden nicht von dansal verwaltet – üblich ist certbot mit dem systemd-Timer `certbot.timer` für die automatische Erneuerung (`systemctl status certbot.timer`).

## E-Mail-Versand mit dem lokalen Standard-Mailserver

dansal verschickt E-Mails für Verifizierungslinks (Veranstaltungsvorschläge, Pinnwand-Einträge, Passwort-Zurücksetzen) und für Einladungen. Wie viele dieser Verifizierungs-Mails in kurzer Zeit verschickt werden dürfen, ist serverseitig gedrosselt – siehe [E-Mail-Versandbremse](Spamschutz#e-mail-versandbremse). Für den Versand gibt es zwei gleichwertige Wege, konfiguriert in `config.yaml` (API) bzw. `web.yaml` (Frontend):

* **Externer SMTP-Server**: `smtp.host`/`smtp.port`/`smtp.username`/`smtp.password`
* **Lokaler MTA** (Standardfall bei einem selbst betriebenen Server mit installiertem Postfix): `smtp.sendmail`, ein Pfad zu einem `sendmail`-kompatiblen Kommando (üblicherweise `/usr/sbin/sendmail`), das Postfix mitbringt. dansal ruft dieses Kommando lokal auf, statt eine Netzwerkverbindung zu einem SMTP-Server aufzubauen.

Der interaktive Installer erkennt einen laufenden Postfix automatisch und schlägt den lokalen MTA als Standard vor:

> Postfix is running (sendmail: /usr/sbin/sendmail). Use local MTA instead of a network SMTP server? [Y/n]

Damit das funktioniert, muss der Systembenutzer `dansal` Postfix' Maildrop-Verzeichnis beschreiben dürfen. Das übernimmt `make setup-instance` automatisch:

```bash
# wird von setup-instance automatisch ausgeführt:
usermod -aG postdrop dansal   # Schreibrecht auf Postfix' Maildrop-Verzeichnis
usermod -aG adm      dansal   # Leserecht auf /var/log/mail.log (für Bounce-Erkennung)
```

Der systemd-Dienst der API ist zusätzlich per `ReadWritePaths=/var/spool/postfix/maildrop` gehärtet, sodass trotz strikter Sandboxing-Einstellungen (`ProtectSystem=strict` u. a.) genau dieser eine Pfad beschreibbar bleibt.

**Bounce-Erkennung**: Der Timer `dansal-mailcheck@<instanz>.timer` liest regelmäßig `/var/log/mail.log` (Postfix' Standard-Logdatei) und markiert E-Mail-Adressen, an die Postfix dauerhaft nicht zustellen konnte, entsprechend im System. Das funktioniert nur mit dem lokalen MTA – bei einem externen SMTP-Server werden Bounces nicht ausgewertet.

Für einen bereits laufenden Server lässt sich die Mail-Konfiguration auch nachträglich über die CLI setzen und testen:

```bash
dansal_admin --config /etc/dansal/<instanz>/config.yaml smtp-show
dansal_admin --config /etc/dansal/<instanz>/config.yaml smtp-set --host smtp.example.com --port 587 --username u@example.com
dansal_admin --config /etc/dansal/<instanz>/config.yaml smtp-test --to test@example.com
```

## Bestehende Instanz aktualisieren

Immer alle Binaries gemeinsam bauen und als Einheit ausrollen, unabhängig davon, welche Datei sich tatsächlich geändert hat – ein selektives Update riskiert eine Mischung aus alten und neuen Binaries:

```bash
make build                        # als normaler Benutzer – sudo hat kein go im PATH
sudo make deploy INSTANCE=prod    # installiert Binaries, startet die Dienste der Instanz neu
```

Fertige `.deb`-Pakete (amd64, arm64) hängen an jedem [GitHub-Release](https://github.com/ademant/dansal/releases). Ein Release entsteht erst, wenn für den Versions-Tag die Qualitätsprüfungen und die vollständige Testreihe im Browser bestanden sind.

## Wartung über systemd-Timer

Neben den vier Diensten aktiviert `setup-instance` fünf wiederkehrende Timer je Instanz:

| Timer | Aufgabe |
|---|---|
| `dansal-fetch@<instanz>.timer` | ruft alle [iCal-/JSON-Feeds](Veranstaltungsimport) ab |
| `dansal-backup@<instanz>.timer` | erstellt ein Datenbank-Backup |
| `dansal-vacuum@<instanz>.timer` | komprimiert die SQLite-Datenbank |
| `dansal-prune-images@<instanz>.timer` | entfernt verwaiste Bilddateien |
| `dansal-mailcheck@<instanz>.timer` | wertet Postfix' Bounce-Log aus (siehe oben) |

Status und Zeitplan eines Timers: `systemctl status dansal-backup@prod.timer` bzw. `systemctl list-timers`.

## Datensicherung

Der Timer `dansal-backup@<instanz>.timer` ruft `dansal_admin backup` auf und legt die Archive in `server.backup_dir` ab (Standard `/var/lib/dansal/<instanz>/backups/`). Ein Archiv enthält beide Datenbanken (`calendar.db`, `web.db`), die Konfiguration samt nginx- und systemd-Dateien der Instanz und die Bilder. Passwort-Hashes und TOTP-Geheimnisse werden standardmäßig herausgenommen; Schlüsseldateien sind nie enthalten.

* **Arten** (`server.backup_mode`): `full` sichert alle Bilder; `incremental` nur die, die sich seit dem letzten Archiv geändert haben; `cumulative` die seit der letzten Vollsicherung. Die Datenbanken sind immer vollständig enthalten.
* **Aufbewahrung** (`server.backup_keep`, Standard 14): Ältere Sicherungen werden gelöscht, eine Vollsicherung aber nur zusammen mit allen Archiven, die auf ihr aufbauen; `-1` behält alle. Fremde Dateien im Verzeichnis werden nie angefasst.
* **Verschlüsselung mit Schlüsseldatei**: Das Installationsskript erzeugt `/etc/dansal/<instanz>/backup.key`; ist `server.backup_encryption_key_file` gesetzt, wird jedes Archiv sofort mit AES-256-GCM verschlüsselt und das Klartext-Archiv entfernt. **Die Schlüsseldatei selbst wird von dansal nicht gesichert** – geht sie verloren, ist keines dieser Archive mehr lesbar. Sie gehört an einen sicheren Ort getrennt von den Backups.
* **Verschlüsselung mit öffentlichen Schlüsseln**: Alternativ werden die Archive für einen oder mehrere Empfänger verschlüsselt (`server.backup_encryption_public_key`, age- oder SSH-Schlüssel). Der Server kennt dann nur öffentliche Schlüssel; entschlüsselt wird mit den üblichen Werkzeugen (`age -d`) auf einem anderen Rechner. Nur in solchen Archiven lassen sich die Passwort-Hashes mit `backup_include_credentials` mitsichern.

Wiederhergestellt wird mit `dansal_admin restore` (bzw. `password-restore` für verschlüsselte Archive), ohne Neustart. Ein ungetestetes Backup ist keins: Am sichersten wird regelmäßig in eine Wegwerf-Instanz zurückgespielt, nie in die laufende – das Vorgehen beschreibt der [Admin Guide](https://github.com/ademant/dansal/blob/main/docs/guides/ADMIN_GUIDE.md#restore-testing-1494-compliance-g13).

## Fehlerbehebung

```bash
# Dienststatus und aktuelle Logs
sudo systemctl status dansal@prod
journalctl -u dansal@prod --since "5 min ago"
journalctl -u dansal-web@prod -f
```

**Nur Warnungen und Fehler anzeigen.** Jeder Logeintrag trägt eine journald-Priorität, die dem Schweregrad entspricht. Mit `-p` filtern:

```bash
# nur Fehler: fehlgeschlagene Anfragen, Jobs und Mails
journalctl -u dansal@prod -p err --since today

# Warnungen und Fehler: abgelehnte Anmeldungen, übersprungene Feed-Einträge, Limits
journalctl -u dansal@prod -p warning --since today

# alles, einschließlich Detailausgaben (nur bei Fehlersuche)
journalctl -u dansal@prod -p debug --since "1 hour ago"
```

Welche Stufen geschrieben werden, legt `log_level` in der Konfiguration fest (Standard `info`):

| Wert | Geschrieben werden |
|---|---|
| `debug` | alles, auch Einzelheiten je Anfrage, Login oder Mail |
| `info` | Start, Admin-Aktionen, Feed-Ergebnisse (Standard) |
| `warning` | Warnungen und Fehler |
| `error` | nur Fehler |

Der Wert steht oben in `config.yaml` (API), `web.yaml`, `webmin.yaml` bzw. `doc.yaml`, z. B.:

```yaml
log_level: warning
```

Nach einer Änderung den Dienst neu starten (`sudo systemctl restart dansal@prod`). Beim Start schreibt die Instanz die gewählte Stufe einmal ins Journal (`log level set: …`). Ein ungültiger Wert verhindert den Start; die Fehlermeldung erscheint dann auf der Konsole.

Achtung: Vor dem Umstellen auf `warning` oder `error` prüfen, ob die Fehler der Instanz über `-p err` weiterhin erscheinen. Ein Zustand, der nur als Info protokolliert wird, fehlt dann in der Ausgabe.

Häufige Ursachen, wenn ein Dienst nicht startet:
* **Port bereits belegt** – ein anderer Prozess nutzt den konfigurierten Port (`ss -tlnp`)
* **Konfigurationsdatei fehlt oder ist ungültig** – `config.yaml` muss existieren und `server.base_url` gesetzt haben
* **Binary nicht installiert** – `make build && sudo make deploy INSTANCE=prod` ausführen
* **nginx meldet einen Zertifikatsfehler** – TLS-Zertifikate mit certbot beziehen, bevor `deploy-nginx` läuft

---

**Hilfe benötigt?** Ein Issue auf [GitHub](https://github.com/ademant/dansal/issues) erstellen.
