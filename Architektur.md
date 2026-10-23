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
* **`web.db`** (nur von **dansal-web** beschrieben) enthält ausschließlich Zustand, der zur Darstellung bzw. zur Fediverse-Anbindung gehört und nichts mit den eigentlichen Veranstaltungsdaten dupliziert: ActivityPub-Actor-Schlüssel, Follower-Listen, bereits zugestellte Aktivitäten, ein Cache eingehender föderierter Veranstaltungen anderer Instanzen, Runtime-Einstellungen (`site_settings`, siehe z. B. den IndexNow-Schlüssel), Vorlagen für den Veranstaltungsassistenten Vorlagen für den Veranstaltungsassistenten und deren Anheftungen (`template_pins`), Geokodierungs-Caches (vorwärts und rückwärts), Alias-Tabellen für Orte, Länder und Regionen (`city_aliases`, `country_aliases`, `region_aliases`), Weiterleitungen alter Organisations-Slugs (`org_slug_redirects`) sowie server-seitig gespeicherte Merklisten (`watchlists`; nur der gehashte Schlüssel, Aufbewahrung standardmäßig 12 Monate, in webmin einstellbar).

**dansal-webmin** hat keine eigene Datenbank: Es liest/schreibt die inhaltlichen Daten über die REST-API bzw. den privilegierten Socket von dansal, und greift für die wenigen web-spezifischen Einstellungen, die es verwaltet, direkt auf `web.db` zu. **dansal-doc** hat überhaupt keine Datenbank – es rendert beim Aufruf einfach die Markdown-Dateien aus `wiki/`.

## Der privilegierte Nebenkanal (Unix-Socket)

Neben der öffentlichen, rate-limitierten REST-API auf Port 8000 öffnet **dansal** zusätzlich einen lokalen Unix-Socket (`server.admin_socket`, standardmäßig `/var/lib/dansal/<instanz>/dansal.sock`). Über diesen Socket – erreichbar nur für Prozesse auf demselben Rechner mit passenden Dateiberechtigungen, ganz ohne Netzwerk-Exposition – sprechen ausschließlich lokale, vertrauenswürdige Werkzeuge mit der API: die CLI `dansal_admin` (Benutzerverwaltung, Backups, Wartung, siehe [Administration](Administration)) und **dansal-webmin** für administrative Aktionen, die über normale REST-Endpunkte hinausgehen. Öffentliche HTTP-Anfragen können diesen Kanal nicht erreichen.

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
