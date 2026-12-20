# Architektur – die Komponenten im Überblick

Während [Administration](Administration) beschreibt, *wie* eine Instanz aufgesetzt wird, geht es hier um das *Wie hängt was zusammen*: die vier systemd-Dienste, nginx als gemeinsamer Eingang, die zwei getrennten SQLite-Datenbanken und das Bilderverzeichnis.

## Die vier Dienste

| Dienst | Aufgabe | Zustand |
|---|---|---|
| **dansal** | REST-API, Kernlogik, Datenhaltung | `calendar.db` (SQLite) + Bilderverzeichnis |
| **dansal-web** | Web-Frontend (HTML), ActivityPub/Fediverse | eigene `web.db` (SQLite) |
| **dansal-webmin** | Admin-Weboberfläche | keine eigene Datenbank |
| **dansal-doc** | Instanz-Dokumentation (dieses Wiki-Pendant) | zustandslos, liest nur `wiki/*.md` |

Nur **dansal** hält die eigentlichen Nutzdaten (Veranstaltungen, Orte, Organisationen, Musiker, Anleiter, Nutzerkonten – siehe [Datenstruktur](Datenstruktur)). **dansal-web** und **dansal-webmin** sind beide Clients seiner REST-API (liest darüber und rendert HTML bzw. ActivityPub-Antworten); **dansal-doc** dagegen ruft niemals die REST-API auf – es rendert beim Aufruf ausschließlich die Markdown-Dateien aus `wiki/` und hat mit den eigentlichen Veranstaltungsdaten gar nichts zu tun.

![](dansal_overview_architektur.svg)

```mermaid
flowchart TB
    Browser["Browser / Fediverse-Server"]
    nginx["nginx (TLS-Terminierung)"]
    web["dansal-web\n:8080"]
    api["dansal\n:8000 (REST-API)"]
    webmin["dansal-webmin\n:8090"]
    doc["dansal-doc\n:8070"]
    caldb[("calendar.db")]
    webdb[("web.db")]
    imgs[["Bilderverzeichnis"]]
    wiki[["wiki/*.md"]]
    sock[["Unix-Socket\n(admin_socket)"]]

    Browser --> nginx
    nginx --> web
    nginx --> api
    nginx --> webmin
    nginx --> doc
    web -- "REST-API (HTTP)" --> api
    webmin -- "privilegierter Kanal" --> sock
    web -- "Fediverse-Quellen, Fotos, Matrix" --> sock
    sock --- api
    webmin --> webdb
    web --> webdb
    api --> caldb
    api --> imgs
    doc --> wiki
```

## nginx als gemeinsamer Eingang

Alle vier Dienste binden nur lokal an `127.0.0.1` – erst nginx macht sie öffentlich erreichbar, terminiert TLS und leitet nach Pfad bzw. Domain an den passenden lokalen Port weiter. Details zu Rate-Limiting, HTTP/3 und den generierten Konfigurationsdateien stehen unter [Administration](Administration#nginx-als-reverse-proxy).

## Zwei getrennte SQLite-Datenbanken

Es gibt bewusst **zwei** unabhängige SQLite-Datenbanken statt einer gemeinsamen:

* **`calendar.db`** (nur von **dansal** beschrieben) ist die alleinige Quelle der Wahrheit für alle inhaltlichen Daten: Veranstaltungen, Orte, Organisationen, Musiker, Anleiter, Tags, Zeitpläne, Eintrittspreise, Serien, Nutzerkonten und API-Schlüssel.
* **`web.db`** (nur von **dansal-web** beschrieben) enthält ausschließlich Zustand, der zur Darstellung bzw. zur Fediverse-Anbindung gehört und nichts mit den eigentlichen Veranstaltungsdaten dupliziert: ActivityPub-Actor-Schlüssel, Follower-Listen, bereits zugestellte Aktivitäten, ein Cache eingehender föderierter Veranstaltungen anderer Instanzen, Runtime-Einstellungen (`site_settings`, siehe z. B. den IndexNow-Schlüssel), Vorlagen für den Veranstaltungsassistenten Vorlagen für den Veranstaltungsassistenten und deren Anheftungen (`template_pins`), Geokodierungs-Caches (vorwärts und rückwärts), Alias-Tabellen für Orte, Länder und Regionen (`city_aliases`, `country_aliases`, `region_aliases`), Weiterleitungen alter Organisations-Slugs (`org_slug_redirects`) server-seitig gespeicherte Merklisten (`watchlists`; nur der gehashte Schlüssel und ggf. der gehashte Kalender-Token, Aufbewahrung standardmäßig 12 Monate, in webmin einstellbar), das Verzeichnis bekannter Fediverse-Server mit Sperren (`remote_instances`), bereits verarbeitete eingehende Aktivitäten zum Erkennen von Mehrfachzustellungen (`processed_inbox_activities`) sowie die Boosts und Favoriten der eigenen Veranstaltungsnachrichten (`event_reactions`).

**dansal-webmin** hat keine eigene Datenbank: Es liest/schreibt die inhaltlichen Daten über die REST-API bzw. den privilegierten Socket von dansal, und greift für die wenigen web-spezifischen Einstellungen, die es verwaltet, direkt auf `web.db` zu. **dansal-doc** hat überhaupt keine Datenbank – es rendert beim Aufruf einfach die Markdown-Dateien aus `wiki/`.

## Zwischenspeicher und Listen-ETags

dansal-web hält häufig gebrauchte Listen (Orte, Organisationen, Musiker, Tags, Tänze) im Speicher und fragt die API bei jedem Zugriff mit `If-None-Match`, ob sich etwas geändert hat. Der ETag dieser Listen wird nicht aus Zeitstempeln berechnet – nicht jeder Schreibweg setzt sie, und Verknüpfungstabellen haben gar keine –, sondern aus Versionszählern: SQLite-Trigger erhöhen bei jedem `INSERT`/`UPDATE`/`DELETE` einen Zähler je Tabelle in `table_versions`, egal wer schreibt (Formular, API, Import, `dansal_admin`, webmin). Eine Änderung ist so innerhalb weniger Sekunden überall sichtbar, ohne dass unveränderte Listen erneut übertragen werden.

## Hintergrundabläufe

Mehrere Aufgaben laufen nicht als Reaktion auf eine Anfrage, sondern als regelmäßiger Abgleich. Das Prinzip ist überall gleich: Der gewünschte Zustand wird aus der Datenbank gelesen, mit dem bereits Erledigten verglichen, und nur die Differenz wird ausgeführt. Damit ist jeder Schreibweg automatisch abgedeckt, und ein Ausfall holt sich beim nächsten Durchlauf selbst nach.

| Ablauf | Dienst | Takt | Aufgabe |
|---|---|---|---|
| Feed-Import | dansal (systemd-Timer) | zeitgesteuert | Feeds abrufen, siehe [Veranstaltungsimport](Veranstaltungsimport) |
| Telegram-Gruppen | dansal | jede Minute | Ankündigungen senden, bearbeiten, als entfernt markieren |
| Matrix-Räume | dansal | jede Minute | Pinnwand-Einträge spiegeln, Räume nach der Veranstaltung schließen |
| Fediverse-Zustellung | dansal-web | regelmäßig | neue Veranstaltungen an Follower, Relay und Tag-Follower |
| Fediverse-Abgleich | dansal-web | alle 5 Minuten | `Update`/`Delete`/`Move` für geänderte Veranstaltungen |
| Server-Verzeichnis | dansal-web | laufend | NodeInfo bekannter Server auffrischen, verstummte Server entfernen |

Telegram und Matrix laufen bewusst in der API und nicht im Web-Frontend: Nur die Datenbank sieht Löschungen und zurückgezogene Veröffentlichungen aller Schreibwege auf einmal.

## Betriebsüberwachung

dansal meldet sich bei systemd als bereit, sobald der HTTP-Port gebunden ist, und sendet danach regelmäßig ein Lebenszeichen (Watchdog) – aber nur, solange eine Testabfrage an die Datenbank gelingt. Hängt der Datenbank-Verbindungspool, bleiben die Lebenszeichen aus und systemd startet den Dienst neu. Dieselbe Prüfung steckt hinter `/api/v1/health`, das bei einem Problem mit 503 und dem Grund antwortet.

## Der privilegierte Nebenkanal (Unix-Socket)

Neben der öffentlichen, rate-limitierten REST-API auf Port 8000 öffnet **dansal** zusätzlich einen lokalen Unix-Socket (`server.admin_socket`, standardmäßig `/var/lib/dansal/<instanz>/dansal.sock`). Über diesen Socket – erreichbar nur für Prozesse auf demselben Rechner mit passenden Dateiberechtigungen, ganz ohne Netzwerk-Exposition – sprechen ausschließlich lokale, vertrauenswürdige Werkzeuge mit der API: die CLI `dansal_admin` (Benutzerverwaltung, Backups, Wartung, siehe [Administration](Administration)), **dansal-webmin** für administrative Aktionen, die über normale REST-Endpunkte hinausgehen, und **dansal-web** für die wenigen Dinge, die aus dem Fediverse bzw. von Besuchern kommen und in der API landen müssen: Veranstaltungen von [Fediverse-Konten als Quelle](Veranstaltungsimport#fediverse-konten-als-quelle), Fotos mit Veranstaltungs-Hashtag zur Freigabe und das Anlegen eines Matrix-Raums beim ersten Klick. Öffentliche HTTP-Anfragen können diesen Kanal nicht erreichen.

## Bilderverzeichnis

Sämtliche inhaltlichen Bilder (Veranstaltungen, Organisationen, Musiker, Anleiter, Orte, Serien, Pinnwand-Anhänge) liegen unterhalb eines einzigen Verzeichnisses, `server.images_dir` bei **dansal** (Standard `/var/lib/dansal/<instanz>/images`):

| Pfad | Inhalt |
|---|---|
| `<images_dir>/<event-id>.avif` | Hauptbild einer Veranstaltung (Standardformat AVIF, alternativ JPEG) |
| `<images_dir>/banner-<event-id>.jpg`, `banner-org-<event-id>.jpg` | automatisch erzeugte Ersatzkarte (Serien-/Organisationsbanner mit Titel/Datum/Ort überlagert), wenn eine Veranstaltung selbst kein eigenes Bild hat – wichtig für Social-Media-Vorschaubilder und strukturierte Daten |
| `<images_dir>/orgs/` | Bannerbilder von Organisationen |
| `<images_dir>/musicians/`, `<images_dir>/locations/`, `<images_dir>/series/` | Fotos zu Musikern, Lagepläne zu Orten, Bilder zu Terminserien |
| `<images_dir>/org-avatars/`, `<images_dir>/musician-avatars/`, `<images_dir>/instructor-avatars/` | kleine quadratische Profilbilder, getrennt von den größeren Bannerbildern oben |
| `<images_dir>/contact_post_images/` | Anhänge zu Pinnwand-Einträgen |

Bilder werden beim Hochladen auf eine maximale Größe verkleinert und direkt ausgeliefert – es gibt keine Größenanpassung pro Anfrage.

**Nicht zu verwechseln**: **dansal-web** hat ein eigenes, viel kleineres `images_dir` (Standard `/var/lib/dansal-web/<instanz>`) – das enthält ausschließlich die drei Branding-Dateien der Instanz (`logo.svg`, `banner.svg`, `favicon.svg`), keine inhaltlichen Bilder. Beide Verzeichnisse haben trotz ähnlichen Namens nichts miteinander zu tun.

---

**Fehler gefunden?** Melde es auf [GitHub](https://github.com/ademant/dansal/issues)
