# Roict

### Jouw kennis. Jouw vergaderingen. Jouw infrastructuur.

![Release](https://img.shields.io/github/v/release/rorymeijer/roict-releases?label=Release&color=blue)
![Downloads](https://img.shields.io/github/downloads/rorymeijer/roict-releases/total?label=Downloads)
![PHP](https://img.shields.io/badge/PHP-8.3%20%7C%208.4-777BB4?logo=php&logoColor=white)
![Database](https://img.shields.io/badge/Database-MySQL%20%7C%20MariaDB-blue)
![Hosting](https://img.shields.io/badge/Hosting-Self--hosted-success)
![AI](https://img.shields.io/badge/Generatieve%20AI-Niet%20nodig-success)
![Ondertekend](https://img.shields.io/badge/Releases-Ondertekend%20(Ed25519)-success)
![Gratis](https://img.shields.io/badge/Gratis-15%20gebruikers-success)

**Roict is een self-hosted werkplatform voor organisaties: een vaste Base met apps erop. Kennis delen en doorzoeken, vergaderen als bestuur, taken bijhouden, dashboards maken en documenten schrijven, allemaal op je eigen server. Zonder generatieve AI en zonder verplichte cloud.**

| 15 gebruikers | Alle apps | Self-hosted | € 0 |
| :---: | :---: | :---: | :---: |
| Gratis inbegrepen | Zet aan wat je nodig hebt | Eigen infrastructuur | Om te beginnen |

**[Download de nieuwste versie](https://github.com/rorymeijer/roict-releases/releases/latest)** · **[Alle releases](https://github.com/rorymeijer/roict-releases/releases)**

> Roict heette eerder **Notitiabase** en daarvoor **KnowledgeCore**. Bestaande installaties werken gewoon door: de ingebouwde updater vindt deze repository vanzelf. Zie [Eerdere namen en oude releases](#eerdere-namen-en-oude-releases).

---

## Inhoudsopgave

- [Wat is Roict?](#wat-is-roict)
- [De Base en de apps](#de-base-en-de-apps)
- [Waarom Roict?](#waarom-roict)
- [Wat de apps doen](#wat-de-apps-doen)
- [Inloggen en beveiliging](#inloggen-en-beveiliging)
- [Ondersteunde bestandsformaten](#ondersteunde-bestandsformaten)
- [Licentie en prijs](#licentie-en-prijs)
- [Systeemvereisten](#systeemvereisten)
- [Installatie](#installatie)
- [Download controleren](#download-controleren)
- [Updates](#updates)
- [Docker en reverse proxy](#docker-en-reverse-proxy)
- [Privacy en verantwoordelijkheid](#privacy-en-verantwoordelijkheid)
- [Veelgestelde vragen](#veelgestelde-vragen)
- [Releases in deze repository](#releases-in-deze-repository)
- [Eerdere namen en oude releases](#eerdere-namen-en-oude-releases)
- [Softwarelicentie](#softwarelicentie)
- [English summary](#english-summary)

## Wat is Roict?

Informatie zit in een organisatie overal: in documenten, wiki's, gedeelde mappen, vergaderstukken, mailtjes en losse lijstjes. Roict brengt dat samen op één plek die je zelf beheert.

Je begint met de **Base**: inloggen, gebruikers, teams, rechten, beheer, updates en zoeken. Daarop zet je de **apps** aan die je nodig hebt. Een kennisbank met een eigen zoek- en antwoordmachine. Vergaderen voor besturen en raden. Taken en acties. Dashboards. Tekst, rekenbladen en presentaties in de browser.

Alles draait op je eigen server, met PHP en MySQL of MariaDB. Er is geen AI-dienst, zoekserver of GPU nodig.

## De Base en de apps

Sinds versie **0.9.42** is elke functie van Roict een app. De Base zelf doet alleen het werk dat elke organisatie nodig heeft:

- Inloggen met wachtwoord, tweestapsverificatie en passkeys.
- Gebruikers, teams, rollen en rechten.
- Beheer, App Store, licenties, huisstijl en logboeken.
- De ingebouwde updater en back-ups.
- Een startpagina met een tegel per app en zoeken over alle apps tegelijk.

Een beheerder zet apps aan en uit in **Beheer → App Store**. Een app die uit staat verdwijnt uit het menu, de rechten en de zoekresultaten, maar de gegevens blijven bewaard. Zet je hem weer aan, dan staat alles er weer.

Bij een nieuwe installatie kies je in de installer welke apps je meteen wilt gebruiken; **Roict Know** (Kennis) staat al aangevinkt. Bestaande installaties houden na de update alles zoals het was.

| App | Wat het is |
|---|---|
| **Roict Know** | Kennis: kennisbanken, documenten, zoeken en gesprekken met controleerbare antwoorden |
| **Roict Meet** | Vergaderen voor besturen en raden: agenda's, stukken, notulen, stemmen en het vergaderboek |
| **Roict Do** | Taken en acties, ook de actiepunten uit vergaderingen |
| **Roict Insight** | Dashboards en grafieken van je eigen gegevens (bèta) |
| **Roict Write / Sheets / Show** | Word-, Excel- en PowerPoint-bestanden maken en samen bewerken in de browser |
| **Roict Graph** | Kennisgraaf: verbanden tussen personen, systemen en begrippen |
| **Roict Connect** | Connectors naar Confluence, Jira, MediaWiki, websites en meer |
| **Roict Spaces** | Werkruimtes: kennisbanken en leden bundelen per team of project |
| **Roict Digest** | Samenvattingen van documenten |
| **Roict Calc** | Rekenmachine met eenheden en formules |
| **Roict Guide** | De ingebouwde handleiding, doorzoekbaar in Know |

Ook de zakelijke inlogmethoden (SAML, AD FS, OpenID Connect, LDAP en SCIM) zijn apps. Wachtwoord en tweestapsverificatie horen bij de Base en staan altijd aan.

Er staan meer apps op de planning, zoals Review, Pulse, Forms, Flow, Poll, Records, Vault en Portal. Je ziet ze als "In ontwikkeling" in de App Store.

## Waarom Roict?

**Controleerbare antwoorden.** Roict Know bouwt antwoorden op uit bestaande passages in je eigen documenten. Je klikt door naar het document, de versie en de passage.

**Geen generatieve AI.** Er gaat niets naar een taalmodel of externe AI-dienst. De antwoordmachine is deterministisch: dezelfde vraag op dezelfde inhoud geeft hetzelfde antwoord.

**Volledig self-hosted.** Installeer Roict op je eigen server, een VM, in Docker of op gewone webhosting. Jij bepaalt waar de gegevens staan.

**Alleen wat je nodig hebt.** Gebruik je alleen Vergaderen? Zet dan alleen Roict Meet aan. Het menu blijft rustig en gebruikers zien alleen wat ze mogen.

**Veilig bijwerken.** Elke release is ondertekend. De updater controleert de handtekening en de checksum, maakt een back-up en zet bij problemen de bestanden terug.

**Weinig eisen aan de server.** PHP en MySQL of MariaDB. Geen aparte zoekserver, AI-server, GPU of Node.js.

## Wat de apps doen

### Roict Know (Kennis)

- Meerdere kennisbanken met eigenaren, leden en rechten.
- Documenten met versies, hoofdstukken, opmerkingen en archief.
- Een eigen zoekmachine en antwoordmachine, zonder AI.
- Gesprekken met vervolgvragen, klikbare bronnen en letterlijke passages.
- Gedeelde gesprekken met opmerkingen en @vermeldingen.
- Gesprekken versleuteld opgeslagen.
- Antwoordsjablonen en een benchmark voor de zoekkwaliteit.

### Roict Meet (Vergaderen)

- Vergaderorganen met voorzitter, secretaris, leden en gasten (ook gasten per vergadering).
- Agenda's, vergaderstukken en een ingebouwde PDF-viewer.
- Uitnodigingen per mail met agenda-bestand (.ics), aanwezigheid en afmelden.
- Notulen per agendapunt, vaststellen en definitief sluiten; export als PDF of Word.
- Stemmen, open of geheim, met uitslag pas na sluiten.
- Jaarplanning en series van vergaderingen.
- Het vergaderboek als PDF in je eigen huisstijl.
- Vastgestelde stukken doorzoekbaar in Know, alleen voor wie ze mag zien.

### Roict Do (Taken en acties)

- Eigen taken en actiepunten uit vergaderingen op één lijst.
- Eigenaar, deadline en status, met herinneringen.

### Roict Insight (bèta)

- Datasets uit CSV, Excel of een tabel in een document.
- Grafieken en dashboards bouwen door te klikken.
- Delen, als PDF exporteren en meldingen bij drempelwaarden.

### Roict Write, Sheets en Show

- Word-documenten, Excel-bestanden met formules en PowerPoint-dia's maken in de browser.
- Samen bewerken en presenteren, met de rechten uit de kennisbank.

### Roict Connect (Connectors)

| Bron | Toepassing |
|---|---|
| Atlassian Confluence | Pagina's en documentatie |
| Atlassian Jira | Issues en projectinformatie (Cloud en Data Center) |
| MediaWiki | Wiki's en kennisartikelen |
| Websites | Webpagina's en online documentatie |
| RSS en Atom | Nieuws en informatiefeeds |
| WebDAV | Externe documentopslag |
| REST | Eigen en externe bronnen |

Connectors synchroniseren volgens een planning. Verwijder je een connector, dan kies je of de documenten blijven of naar het archief gaan.

### De Base

- Startpagina met een tegel per app en zoeken over alle apps.
- Gebruikersbeheer, ook meerdere accounts tegelijk, uitnodigingen per mail en tijdelijke wachtwoorden.
- Teams, rollen en een rechtenbeleid per organisatie.
- Beheeroverzicht met gezondheidsscore, taken, auditlog en applicatielog.
- Huisstijl: logo, kleuren en de productnaam.
- Directe links naar elke pagina.
- Ingebouwde updater, back-ups (ook versleuteld) en terugzetten naar een oudere versie.

## Inloggen en beveiliging

- Lokale accounts met wachtwoord.
- Tweestapsverificatie, ook verplicht te stellen, en passkeys.
- SAML, AD FS, OpenID Connect en LDAP als apps; SCIM om accounts automatisch bij te werken.
- Automatische schermvergrendeling na een tijd zonder activiteit.
- IP-filter, blokkade na te veel mislukte pogingen en overzicht van actieve sessies.
- Versleutelde opslag van gesprekken en koppelgegevens.
- Versleutelde back-ups.
- Auditlog van beheeracties.
- Ondertekende releases: de updater installeert alleen pakketten met een geldige handtekening.

## Ondersteunde bestandsformaten

| Categorie | Formaten |
|---|---|
| Tekst | TXT, MD |
| Microsoft Office | DOCX, XLSX, PPTX |
| PDF | PDF met tekstlaag |
| Tabellen | CSV |
| Gestructureerde gegevens | JSON, XML |
| Web | HTML |
| E-mail | EML |

Een gescande PDF zonder tekstlaag moet eerst door tekstherkenning (OCR).

## Licentie en prijs

**Roict is gratis voor 15 gebruikers, ook voor commercieel gebruik.** Alle apps zijn op dit moment inbegrepen.

Heb je meer gebruikers nodig? Dan voeg je licentiecodes toe in **Beheer → Licenties**. Je hoeft niet opnieuw te installeren of over te stappen naar een andere editie.

- Iedere actieve gebruiker gebruikt één plek.
- Een gedeactiveerd account geeft zijn plek vrij.
- Licentiecodes zijn ondertekend en worden offline gecontroleerd. Roict belt niet naar huis.
- Updates blijven altijd beschikbaar.

Roict kan per app een licentie vragen. Op dit moment is elke app gratis; als dat verandert, staat het in de releasenotes en in de App Store.

Er is geen support; er is een uitgebreide ingebouwde handleiding (Roict Guide). De volledige voorwaarden staan in de licentie die bij elk pakket zit (`LICENSE`).

## Systeemvereisten

| Onderdeel | Vereiste |
|---|---|
| PHP | 8.3 of 8.4 |
| Database | MySQL 8.0+ of MariaDB 10.11+ (één van beide) |
| Webserver | Apache of Nginx |
| Verbinding | HTTPS |
| Zoekserver, Node.js, AI, GPU | Niet nodig |

**Verplichte PHP-extensies:** `pdo_mysql`, `mbstring`, `fileinfo`, `json`.

**Aanbevolen:** `intl`, `dom`, `libxml`, `curl`, `openssl`, `sodium`, `zlib`, `zip`, `gd`.

| Functie | Extensies |
|---|---|
| Automatische updates (met handtekening) | `curl`, `sodium` en `zip` of `zlib` |
| Office- en HTML-import | `dom`, `libxml`, `zip` |
| Connectors en website-import | `curl` |
| Logo's in PDF's | `gd` |

De installer controleert dit allemaal en zegt per punt wat je moet doen.

**Apache** heeft `mod_rewrite` en `AllowOverride All` nodig voor de meegeleverde `.htaccess`. **Nginx** leest geen `.htaccess`: zet de routering en toegangsregels in de serverconfiguratie.

## Installatie

1. **Download** `roict-X.Y.Z.zip` van de [nieuwste release](https://github.com/rorymeijer/roict-releases/releases/latest). Het pakket bevat alle PHP-bibliotheken; Composer is niet nodig.
2. **Controleer** de download (zie hieronder).
3. **Pak uit** en upload alles naar je server, ook verborgen bestanden zoals `.htaccess`.
4. **Zet de documentroot** van je (sub)domein op de map `public/`. Alleen die map hoort via internet bereikbaar te zijn. Gebruikt je hoster een vaste map zoals `public_html/`, zet daar dan de inhoud van `public/` en de rest ernaast, buiten de webroot.
5. **Open** `https://jouw-domein/install.php`. De installer controleert PHP, extensies, HTTPS, schrijfrechten en de mapindeling.
6. **Vul de database in.** Bestaat de database nog niet, dan maakt Roict hem aan als de gebruiker dat mag.
7. **Kies je apps.** Roict Know staat aangevinkt; de rest kun je later altijd aanzetten.
8. **Maak het eerste beheerdersaccount** aan, met een sterk en uniek wachtwoord.
9. **Stel de cron of webcron in** die de installer aan het eind laat zien.

Wil je voorkomen dat een vreemde de installatie start? Zet dan vooraf een willekeurig geheim van minstens 24 tekens in `storage/install.key`.

## Download controleren

Elke release heeft drie bestanden:

| Bestand | Wat het is |
|---|---|
| `roict-X.Y.Z.zip` | Het volledige installatiepakket |
| `roict-X.Y.Z.zip.sha256` | De SHA-256-checksum |
| `roict-X.Y.Z.zip.sig` | De Ed25519-handtekening van de uitgever |

**Checksum controleren**

```sh
# Linux
sha256sum -c roict-X.Y.Z.zip.sha256
# macOS
shasum -a 256 -c roict-X.Y.Z.zip.sha256
```

```powershell
# Windows
(Get-FileHash roict-X.Y.Z.zip -Algorithm SHA256).Hash
# vergelijk met de waarde in roict-X.Y.Z.zip.sha256
```

**Handtekening controleren**

Na het uitpakken kun je de handtekening controleren met het meegeleverde script (PHP met `sodium`):

```sh
php bin/verify-release.php /pad/naar/roict-X.Y.Z.zip /pad/naar/roict-X.Y.Z.zip.sig
```

Je ziet `Handtekening klopt.` als het pakket echt van de uitgever komt en onderweg niet is veranderd.

De openbare sleutel waarmee releases worden ondertekend:

```
Hh/9JokxTAQIeHjjVFFIu+pp6DwKhuDKbA+F0raFAEo=
```

De ingebouwde updater doet beide controles automatisch.

## Updates

Roict werkt zichzelf bij vanuit **Beheer → Updates en backups**. Een GitHub-token is niet nodig.

De updater:

1. Zoekt nieuwe releases in deze repository.
2. Downloadt het pakket.
3. Controleert de handtekening en de SHA-256-checksum.
4. Zet Roict even in onderhoudsmodus en maakt een databaseback-up.
5. Vervangt de programmabestanden; je instellingen en `storage/` blijven staan.
6. Voert de databasemigraties uit.
7. Zet bij een fout de oude bestanden terug.

Met SSH kan het ook vanaf de commandline, in de hoofdmap van de installatie:

```sh
php bin/update.php run
```

Blijft de server na een onderbroken update in onderhoud hangen, dan rond je hem af met `php bin/update.php continue`.

**Terugzetten naar een oudere versie** kan in hetzelfde scherm, maar niet altijd. Elke release noemt in de notes een `min-downgrade`: de oudste versie waar je nog veilig naar terug kunt. Sommige migraties zijn eenrichtingsverkeer.

**Back-ups.** De update-back-up vervangt geen eigen back-upplan. Bewaar regelmatig een kopie van de database, `storage/` en je configuratie. Gebruik je versleutelde back-ups, bewaar `storage/backup.key` dan apart.

## Docker en reverse proxy

Roict draait prima in Docker met PHP, een webserver en MySQL of MariaDB. Let op:

- Documentroot naar `public/`.
- Blijvende opslag voor `storage/` en de database.
- Wil je de ingebouwde updater gebruiken, dan moeten de programmabestanden schrijfbaar zijn voor PHP. Bij een read-only image werk je bij door een nieuw image te bouwen met de nieuwe release; de migraties lopen bij de eerste start.

Achter een reverse proxy (Caddy, Nginx, Apache, Traefik) moet de proxy laten weten dat de bezoeker HTTPS gebruikt, meestal met `X-Forwarded-Proto`. Voor Apache kan dit als lokale aanvulling in `.htaccess` (de updater laat dit blok staan):

```apache
# Lokale aanvullingen (behouden door de updater)
SetEnvIf X-Forwarded-Proto "^https$" HTTPS=on
```

Vertrouwde proxy's stel je in via `storage/proxy.json`. Vertrouw doorgestuurde headers alleen van je eigen proxy.

## Privacy en verantwoordelijkheid

Je gegevens blijven op je eigen server. Roict stuurt geen documenten naar een AI-dienst.

Roict praat alleen met de buitenwereld als jij daarvoor kiest: bij het zoeken naar updates, connectors, website-import, externe inlogdiensten en het versturen van mail.

De beheerder blijft verantwoordelijk voor een veilige server, HTTPS, back-ups, de juiste rechten en het naleven van wet- en regelgeving. Roict maakt een organisatie niet vanzelf AVG-proof; er zit wel een sjabloon voor een privacyverklaring en een gegevensexport per gebruiker in.

## Veelgestelde vragen

**Is Roict gratis?**
Ja, voor 15 gebruikers, ook commercieel. Alle apps zijn op dit moment inbegrepen.

**Moet ik alle apps gebruiken?**
Nee. Zet alleen aan wat je nodig hebt. Je kunt Roict bijvoorbeeld alleen voor vergaderen gebruiken.

**Gebruikt Roict AI?**
Nee. Er is geen taalmodel en geen API-sleutel nodig. De zoek- en antwoordmachine is eigen code en werkt deterministisch.

**Heb ik een zoekserver, GPU of Node.js nodig?**
Nee.

**Kan het op gewone webhosting?**
Ja, als de hoster aan de systeemvereisten voldoet. SSH is niet nodig, wel handig.

**Ik gebruik nog Notitiabase of KnowledgeCore. Wat moet ik doen?**
Niets bijzonders. Werk bij via Beheer → Updates en backups. De updater stapt vanzelf over naar deze repository.

**Kan ik later meer gebruikers toevoegen?**
Ja, met licentiecodes in Beheer → Licenties, zonder opnieuw te installeren.

**Zijn antwoorden altijd juist?**
Nee. Een antwoord is zo goed als de documenten waar het uit komt. Daarom staat de bron er altijd bij.

**Is Roict open source?**
Nee. Deze repository verspreidt alleen de releasepakketten en productinformatie.

## Releases in deze repository

Elke release heeft een tag `vX.Y.Z` en de drie bestanden `roict-X.Y.Z.zip`, `.zip.sha256` en `.zip.sig`. Gebruik altijd die zip; de "Source code"-archieven die GitHub zelf toevoegt zijn geen installatiepakket.

De releasenotes noemen nieuwe functies, verbeteringen, migraties, aandachtspunten bij het bijwerken en de `min-downgrade`.

De huidige reeks is 0.9.x, op weg naar 1.0.

**[Nieuwste release](https://github.com/rorymeijer/roict-releases/releases/latest)** · **[Volledige geschiedenis](https://github.com/rorymeijer/roict-releases/releases)**

## Eerdere namen en oude releases

| Periode | Naam | Pakketnaam |
|---|---|---|
| tot en met 0.9.16 | KnowledgeCore | `knowledgecore-X.Y.Z.zip` |
| 0.9.16 tot en met 0.9.41 | Notitiabase | `notitiabase-X.Y.Z.zip` |
| vanaf 0.9.42 | Roict | `roict-X.Y.Z.zip` |

Deze repository bevat ook de oudere releases onder hun oude pakketnaam. De updater accepteert alle drie de namen. Een installatie op een oude versie zoekt eerst hier en valt terug op de oude repositories als dat nodig is, dus je hoeft niets aan te passen.

## Softwarelicentie

Roict is propriëtaire software. Copyright © 2026 Rory Meijer. Alle rechten voorbehouden.

Gratis gebruikersplekken betekenen niet dat Roict open source is. Het gebruik valt onder de licentievoorwaarden in `LICENSE` in elk pakket (Nederlands recht).

## English summary

**Roict** is a self-hosted work platform for organisations: a bare **Base** (sign-in, users, teams, permissions, admin, updates, search) with **apps** on top that you switch on as needed.

- **Roict Know**: knowledge bases with a deterministic search and answer engine and verifiable source citations. No generative AI.
- **Roict Meet**: board meetings with agendas, documents, minutes, voting and a branded meeting book.
- **Roict Do**, **Insight**, **Write / Sheets / Show**, **Graph**, **Connect**, **Spaces**, **Digest**, **Calc**, **Guide**, plus SAML, AD FS, OIDC, LDAP and SCIM sign-in apps.

Free for up to 15 users, commercial use included; all apps are currently included. Runs on PHP 8.3/8.4 with MySQL 8+ or MariaDB 10.11+. No search server, GPU or AI service needed.

Every release is signed (Ed25519) and ships with a SHA-256 checksum; the built-in updater verifies both before installing. Download `roict-X.Y.Z.zip`, point your document root to `public/` and open `/install.php`.

The interface and documentation are in Dutch, with an English interface available. Roict was previously called Notitiabase and KnowledgeCore; existing installations update seamlessly.

**[Download the latest release](https://github.com/rorymeijer/roict-releases/releases/latest)**

---

**Roict** · Jouw kennis. Jouw vergaderingen. Jouw infrastructuur.

Copyright © 2026 Rory Meijer. Alle rechten voorbehouden.
