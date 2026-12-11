# KnowledgeCore

KnowledgeCore is een zelf te hosten kennisbank met een eigen zoek- en antwoordmachine, geschreven in PHP met MySQL of MariaDB. Je stelt een vraag en krijgt een antwoord dat bestaat uit letterlijke passages uit je eigen documenten, met een klikbare verwijzing naar de bron en de precieze versie. Er komt geen AI, geen taalmodel en geen externe zoekdienst aan te pas: dezelfde vraag op dezelfde inhoud geeft altijd hetzelfde antwoord.

Deze repository bevat alleen de releasepakketten. De broncode is niet openbaar.

> **English summary:** KnowledgeCore is a self-hosted knowledge base for PHP 8.3+ and MySQL/MariaDB. It answers questions deterministically with verbatim source passages from your own documents, without AI or external services. This repository only hosts the release packages; the source code is private. Download the latest zip under [Releases](../../releases), upload it to your host, point the document root at `public/` and open `/install.php`. Existing installations update themselves from *Beheer → Updates*. The interface and documentation are in Dutch.

## Wat kan het?

- **Antwoorden met bronnen:** elk antwoord toont de passages waar het op is gebaseerd, met een link naar het document, de versie en de alinea.
- **Kennisbanken en werkruimtes:** organiseer inhoud per team of onderwerp, met eigenaars, leden en deelrechten.
- **Importeren:** TXT, Markdown, CSV, JSON, HTML, XML, DOCX, XLSX, PPTX, PDF (met tekstlaag) en EML.
- **Websites en koppelingen:** crawl een website of synchroniseer vanuit Confluence, Jira, MediaWiki, RSS/Atom, WebDAV of een eigen REST-bron.
- **Zoeken, gesprekken en kennisgraaf:** zoek op passages, voer gesprekken met vervolgvragen en bekijk relaties tussen onderwerpen.
- **Beheer:** gebruikers en rollen, rechtenbeleid per organisatie, taken, auditlog, systeemstatus, antwoordsjablonen en een benchmark voor de zoekkwaliteit.
- **Beveiliging:** tweestapsverificatie, versleutelde opslag van koppelingsgegevens en een auditlog.
- **Ingebouwde updater:** bijwerken vanuit het beheerscherm, met controlesom, databasebackup en automatisch terugzetten als er iets misgaat.
- **Draait op gewone webhosting:** geen SSH, Node of aparte zoekserver nodig.

## Vereisten

- PHP 8.3 of 8.4
- MySQL 8.0+ of MariaDB 10.11+
- Apache met `mod_rewrite` en `AllowOverride All`, of Nginx
- HTTPS
- Verplichte PHP-extensies: `pdo_mysql`, `mbstring`, `fileinfo`, `json`
- Aanbevolen PHP-extensies: `intl`, `dom`, `libxml`, `curl`, `openssl`, `zlib` en/of `zip`
  - `curl` en `zlib` (of `zip`) zijn nodig voor automatische updates.
  - `dom` en `zip` zijn nodig voor HTML-, XML- en Office-import.
  - `curl` is nodig voor website-import en koppelingen.

`install.php` controleert dit allemaal en vertelt per punt wat je moet doen.

## Installeren

1. Download `knowledgecore-X.Y.Z.zip` bij de nieuwste [release](../../releases). Controleer desgewenst de download met het bijbehorende `.sha256`-bestand.
2. Pak de zip uit en upload de inhoud naar je hosting. Zet bij FTP verborgen bestanden aan, zodat de `.htaccess`-bestanden meekomen.
3. Stel de documentroot van je (sub)domein in op de map `public/`. Heeft je provider een vaste map zoals `public_html/`, zet dan de inhoud van `public/` daarin en de overige mappen ernaast, buiten de webroot.
4. Open `https://jouw-domein/install.php` en klik op **Start installatie**.
5. Vul de databasegegevens en je beheerdersaccount in en klik op **Installeren**. Bestaat de database nog niet, dan maakt KnowledgeCore hem aan als de databasegebruiker dat mag.
6. Zet na afloop de cronregel of webcronopdracht die de laatste pagina toont.

Wil je niet dat de eerste bezoeker de installatie kan starten? Zet dan vooraf een bestand `storage/install.key` neer met een willekeurig geheim van minimaal 24 tekens.

Zit je achter een proxy: Zet dan in de `public/.htaccess` het volgende erbij:
# Lokale aanvullingen (behouden door de updater)
SetEnvIf X-Forwarded-Proto "^https$" HTTPS=on
## Bijwerken

Ga in KnowledgeCore naar **Beheer → Updates** en kies **Bijwerken naar …**. De updater haalt het pakket uit deze repository, controleert de SHA-256-controlesom, maakt een databasebackup, plaatst de nieuwe bestanden en voert de databasemigraties uit. Mislukt er iets, dan zet hij de oude bestanden terug. Je hebt hiervoor geen GitHub-token nodig. Je eigen gegevens in `storage/` worden nooit aangeraakt.

Met SSH kan het ook: `php bin/update.php run`.

## Docker

KnowledgeCore draait ook in een container met Apache en PHP. Let op twee dingen als je de ingebouwde updater wilt gebruiken:

- Mount de projectmap en `public/` **niet** met `:ro`.
- Geef PHP eenmalig eigenaarschap van de bestanden: `docker exec -u 0 <container> chown -R www-data:www-data /var/www`

Wil je de code liever alleen-lezen houden, werk dan bij door een nieuwe release uit te pakken of een nieuw image te bouwen. Laat bij een HTTPS-proxy de proxy `X-Forwarded-Proto` doorgeven.

## Releasepakketten

Elke release heeft de tag `vX.Y.Z` en bevat twee bestanden:

- `knowledgecore-X.Y.Z.zip`: het volledige pakket, inclusief PHP-dependencies
- `knowledgecore-X.Y.Z.zip.sha256`: de controlesom

Wat er per versie is veranderd, staat in de releasenotes.

## Licentie

Alle rechten voorbehouden. Je mag de releases gebruiken zoals de eigenaar dat toestaat; er is geen open-sourcelicentie van toepassing.
