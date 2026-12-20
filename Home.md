# dansal – Veranstaltungsplattform für Tanzgemeinschaften

![](dansal_overview_home.svg)

**dansal** ist eine Open-Source-Kalender- und Veranstaltungsplattform für Tanzgemeinschaften – von Bal-folk und Fest-noz über Tango bis hin zu Salsa-Festivals und Workshops. Für Bal-folk entwickelt können aber auch andere Tanzrichtungen verwaltet werden, vor allem, wenn ein Verein nicht nur Bal-folk-Veranstaltungen anbietet.

## Was kann dansal?

- 🗺️ **Interaktive Karte**: Alle kommenden Veranstaltungen auf einer Karte mit Geodaten
- 📌 **Community-Pinnwand**: Mitfahrgelegenheiten, Unterkünfte und Ticketbörse direkt an jeder Veranstaltung
- 📅 **Veranstaltungen verwalten**: Bälle, Workshops, Festivals und Kombinationen davon, inklusive mehrtägiger Veranstaltungen und Zeitpläne mit mehreren Räumen
- 🔄 **Automatischer Import**: Veranstaltungen können automatisch aus iCal-, RSS- oder JSON-Feeds und von Fediverse-Konten (z. B. Mobilizon) importiert werden, auf Wunsch erst nach Prüfung
- 🌐 **Fediverse-Anbindung**: Veranstaltungen und Organisationen werden automatisch über ActivityPub veröffentlicht (Mastodon, Mobilizon, Gancio & Co.)
- 📣 **Telegram und Matrix**: Ankündigungen in Telegram-Gruppen der Instanz und der Organisationen, ein öffentlicher Matrix-Raum je Veranstaltung
- 🧩 **Einbetten, Bildschirme, Druck**: Widgets für fremde Webseiten, benannte Sammlungen, Vollbildanzeige für Monitore, Poster und druckbare Zeitpläne
- 💻 **Online und hybrid**: Veranstaltungen können vor Ort, online oder beides sein
- 🌍 **Mehrsprachigkeit**: Die Oberfläche ist in 12 Sprachen verfügbar (nicht zwingend die Inhalte, wie z. B. Veranstaltungsbeschreibungen)
- 🔐 **Rollenbasierte Zugriffsrechte**: Administrator, Publisher, Benutzer und Besucher haben unterschiedliche Rechte

## Warum dansal? – Vorteile für Besucher

- **Alles auf einen Blick**: Karte und Wochenkalender zeigen kommende Veranstaltungen einer ganzen Region auf einmal, statt mehrere Facebook-Gruppen, Newsletter oder Vereinsseiten einzeln durchsuchen zu müssen
- **Keine Anmeldung nötig**: Veranstaltungen finden, Organisationen entdecken und sogar Beiträge auf der Community-Pinnwand hinterlassen – alles ohne Benutzerkonto
- **Datensparsam**: Es werden grundsätzlich keine personenbezogenen Daten gespeichert (siehe [Datenschutz](#datenschutz))
- **Community-Pinnwand**: Mitfahrgelegenheiten, Unterkünfte, Ticketbörse und Fundbüro direkt an jeder Veranstaltung – ohne separate Gruppen oder Threads
- **Vernetzt übers Fediverse**: Veranstaltungen und Organisationen lassen sich über ActivityPub abonnieren (z. B. mit Mastodon) – Updates erreichen dich dort, wo du ohnehin schon bist
- **Mobil optimiert**: Wischgesten, Touch-Bedienung und automatischer Dunkelmodus, ohne Kompromisse gegenüber der Desktop-Ansicht

## Warum dansal? – Vorteile für Organisatoren

- **Größere Reichweite**: Zentrale Anlaufstelle für Veranstaltungen einer größeren Region
- **Geringer Aufwand**: Veranstaltungen auf eigener Webseite werden einfach kopiert
- **Datenhoheit**: Änderungen an der eigenen Seite werden übernommen, ohne das mehrere Plattformen aktuell gehalten werden müssen.
- **Speziell für Tanzveranstaltungen**: Veranstaltungen und Orte lassen sich speziell für Tanzveranstaltungen charakterisieren.


## Rollenübersicht

| Rolle | Berechtigungen |
|---|---|
| **Besucher** (nicht angemeldet) | Veranstaltungen ansehen, Pinnwand-Einträge erstellen (mit Verifizierung) |
| **Benutzer** | Veranstaltungen, Orte, Organisationen und Musiker für die eigene Organisation anlegen und verwalten |
| **Publisher** | Veranstaltungen, Orte und Musiker erstellen/bearbeiten (Dienstkonto, z. B. für automatisierte Importe) |
| **Administrator** | Voller Zugriff auf alle Funktionen und Einstellungen der Instanz |

## Datenschutz

dansal speichert grundsätzlich keine personenbezogenen Daten.

Ausnahmen:
* Cookies werden nur verwendet, um die Sprache dauerhaft zu speichern.
* E-Mail-Adressen werden für einzelne Aktionen verifiziert, um Spam zu vermeiden. Die E-Mail-Adresse wird sofort nach Verifizierung gelöscht.
* Spiegelt ein Matrix-Raum die Pinnwand einer Veranstaltung, erscheinen dort Art, Ort, Personenzahl und Text eines Eintrags – nie Kontaktdaten. Der Raum ist öffentlich lesbar.
* Eine auf dem Server gespeicherte Merkliste und ihr Kalender-Abo sind nur über zufällige Schlüssel erreichbar; gespeichert werden davon nur Hashwerte.
* Zur Nutzung der Pinnwand wird die E-Mail-Adresse so lange gespeichert, wie der Eintrag vorhanden ist. Die Einträge sind auf eine Veranstaltung bezogen und werden nach der Veranstaltung gelöscht (3 Tage als Regel; Fundbüro-Einträge bis zu 30 Tage nach der Veranstaltung).

## Weitere Themen

| Seite | Inhalt |
|---|---|
| [Datenstruktur](Datenstruktur) | Wie Veranstaltungen, Orte, Organisationen, Musiker und Anleiter zusammenhängen |
| [Veranstaltungsimport](Veranstaltungsimport) | Wie Veranstaltungen per Feed, iCal-Link, manuell oder anonym in dansal gelangen |
| [Importformate](Importformate) | Welche Feed-Formate (iCal, RSS, JSON) dansal liest und wie deren Felder zugeordnet werden |
| [Veranstaltungsexport](Veranstaltungsexport) | iCal-/RSS-/JSON-Abos, Fediverse, Telegram und Matrix, Einbettung, Sammlungen und Bildschirmanzeige |
| [Konto](Konto) | Anmeldemethoden im Vergleich sowie der Unterschied zwischen Registrierung und Einladung |
| [Spamschutz](Spamschutz) | Die mehrschichtige Absicherung von Veranstaltungsvorschlag und Registrierung gegen Bots |
| [Administration](Administration) | Eine eigene Instanz mit systemd, nginx und lokalem Mailserver betreiben, Datensicherung |
| [Datenschutzvorfall](Datenschutzvorfall) | Reaktionsplan bei einer Datenschutzverletzung (DSGVO Art. 33/34) |
| [Architektur](Architektur) | Die vier Dienste, nginx, die beiden SQLite-Datenbanken, Hintergrundabläufe und das Bilderverzeichnis im Überblick |

## Mehr erfahren

Diese Seite beschreibt dansal als Software – Funktionen, die für jede dansal-Instanz gelten. Eine Anleitung zur Nutzung einer konkreten dansal-Instanz (Veranstaltung vorschlagen, Pinnwand nutzen usw.) findest du direkt auf der jeweiligen Instanz selbst, meist verlinkt im Footer unter „Hilfe“.

- **Fehler melden**: [GitHub Issues](https://github.com/ademant/dansal/issues)
- **Quellcode**: Dieses Repository
- **Lizenz**: MIT
