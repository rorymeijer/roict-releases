# NotitiaBase

### Jouw kennis. Jouw infrastructuur. Jouw controle.

![Release](https://img.shields.io/github/v/release/rorymeijer/notitiabase-releases?label=Release&color=blue)
![Downloads](https://img.shields.io/github/downloads/rorymeijer/notitiabase-releases/total?label=Downloads)
![PHP](https://img.shields.io/badge/PHP-8.3%20%7C%208.4-777BB4?logo=php&logoColor=white)
![Database](https://img.shields.io/badge/Database-MySQL%20%7C%20MariaDB-blue)
![Hosting](https://img.shields.io/badge/Hosting-Self--hosted-success)
![AI](https://img.shields.io/badge/Generatieve%20AI-Niet%20nodig-success)
![Licentie](https://img.shields.io/badge/Licentie-Proprietary-orange)
![Gratis](https://img.shields.io/badge/Gratis-15%20gebruikers-success)

**Het professionele self-hosted kennisplatform waarmee organisaties hun kennis centraal beschikbaar, doorzoekbaar en toegankelijk maken. Zonder generatieve AI. Zonder verplichte cloud. Zonder betaalde functiemodules.**

NotitiaBase brengt documenten, kennisbanken, websites en bestaande informatiesystemen samen in één centrale omgeving. Stel vragen aan je eigen kennisbank en ontvang controleerbare antwoorden met directe verwijzingen naar de oorspronkelijke bronnen.

| 15 gebruikers | Alle functionaliteiten | Self-hosted | € 0 |
| :---: | :---: | :---: | :---: |
| Gratis inbegrepen | Geen betaalmuur | Eigen infrastructuur | Software-instapkosten |

**[Download de nieuwste versie](https://github.com/rorymeijer/notitiabase-releases/releases/latest)** · **[Bekijk alle releases](https://github.com/rorymeijer/notitiabase-releases/releases)**

---

## Inhoudsopgave

- [Over NotitiaBase](#over-notitiabase)
- [Waarom NotitiaBase?](#waarom-notitiabase)
- [Voor wie is NotitiaBase?](#voor-wie-is-notitiabase)
- [Hoe werkt NotitiaBase?](#hoe-werkt-notitiabase)
- [Functionaliteiten](#functionaliteiten)
- [Ondersteunde bestandsformaten](#ondersteunde-bestandsformaten)
- [Integraties en connectors](#integraties-en-connectors)
- [Licentiemodel](#licentiemodel)
- [Systeemvereisten](#systeemvereisten)
- [Installatie](#installatie)
- [Docker](#docker)
- [Reverse proxy](#reverse-proxy)
- [Updates](#updates)
- [Beveiliging en privacy](#beveiliging-en-privacy)
- [Veelgestelde vragen](#veelgestelde-vragen)
- [Ontwikkeling en releases](#ontwikkeling-en-releases)
- [Softwarelicentie](#softwarelicentie)
- [English summary](#english-summary)

## Over NotitiaBase

Organisaties beschikken over steeds meer informatie. Deze informatie is vaak verspreid over documenten, intranetten, gedeelde mappen, kennisbanken en verschillende applicaties.

Het vinden van de juiste informatie kost daardoor onnodig veel tijd. Bovendien is het niet altijd duidelijk of gevonden informatie betrouwbaar, actueel of volledig is.

NotitiaBase brengt deze kennis samen en maakt deze toegankelijk vanuit één centraal platform.

Het platform combineert:

- Kennismanagement.
- Documentbeheer.
- Informatieontsluiting.
- Vraaggestuurd zoeken.
- Brongebonden antwoorden.
- Kennisintegraties.
- Gebruikers- en rechtenbeheer.
- Organisatiebreed beheer.

NotitiaBase beschikt over een eigen zoek- en antwoordmachine, ontwikkeld zonder afhankelijkheid van generatieve AI, grote taalmodellen of externe zoekdiensten.

De software draait binnen jouw eigen hostingomgeving, zodat jouw organisatie zelf bepaalt waar de informatie wordt opgeslagen en wie toegang krijgt.

## Waarom NotitiaBase?

### Controleerbare antwoorden

Antwoorden worden opgebouwd uit bestaande passages binnen jouw kennisbronnen.

Gebruikers kunnen direct terug naar het oorspronkelijke document, de betreffende documentversie en de relevante passage.

### Geen generatieve AI

NotitiaBase gebruikt geen generatieve AI of externe taalmodellen voor het beantwoorden van vragen.

De antwoordmachine werkt deterministisch: dezelfde vraag op dezelfde inhoud levert onder dezelfde instellingen hetzelfde antwoord op.

### Volledig self-hosted

Installeer NotitiaBase op je eigen server, virtuele machine, Docker-omgeving of geschikte webhosting.

Er is geen verplichte externe cloudomgeving nodig.

### Eén platform voor alle kennis

Combineer verschillende documenten, websites en informatiesystemen binnen centrale kennisbanken en werkruimtes.

### Professioneel gebruikersbeheer

Beheer gebruikers, rollen, toegangsrechten, authenticatiemethoden en gebruikerslicenties vanuit één centrale beheeromgeving.

### Geen betaalde functiemodules

Alle functionaliteiten zijn beschikbaar voor iedere installatie.

Je betaalt uitsluitend wanneer je meer gebruikerscapaciteit nodig hebt.

### Beperkte infrastructuurvereisten

NotitiaBase draait op PHP en MySQL of MariaDB.

Een afzonderlijke zoekserver, AI-server, GPU of Node.js-omgeving is niet vereist.

## Voor wie is NotitiaBase?

NotitiaBase is geschikt voor organisaties en professionals die hun informatievoorziening beter willen organiseren en ontsluiten.

| Doelgroep | Mogelijke toepassing |
|---|---|
| Bedrijven | Centrale bedrijfskennis en interne documentatie |
| Overheidsorganisaties | Beleid, regelgeving, procedures en werkinstructies |
| IT-afdelingen | Technische documentatie en beheerinformatie |
| Functioneel beheer | Applicatiekennis, processen en gebruikershandleidingen |
| Servicedesks | Kennisartikelen, oplossingen en ondersteuning |
| HR-afdelingen | Personeelsregelingen en interne procedures |
| Onderwijsinstellingen | Lesmateriaal, handleidingen en institutionele kennis |
| Projectteams | Projectdocumentatie en kennisoverdracht |
| Verenigingen | Reglementen, bestuursinformatie en documentatie |
| Kleine ondernemingen | Centrale opslag en ontsluiting van bedrijfskennis |
| Particulieren | Persoonlijke kennisbanken en documentatie |

## Hoe werkt NotitiaBase?

NotitiaBase maakt bestaande informatie toegankelijk via een eigen zoek- en antwoordmachine.

### 1. Verzamel informatie

Importeer documenten of verbind bestaande informatiebronnen met NotitiaBase.

### 2. Organiseer kennis

Verdeel informatie over kennisbanken en werkruimtes. Bepaal welke gebruikers toegang krijgen tot welke informatie.

### 3. Verwerk en indexeer

NotitiaBase verwerkt de beschikbare documenten en maakt relevante tekstpassages doorzoekbaar.

### 4. Stel een vraag

Gebruikers kunnen in natuurlijke taal vragen stellen aan de beschikbare kennisbanken.

### 5. Ontvang een controleerbaar antwoord

De antwoordmachine zoekt relevante informatie en stelt een antwoord samen op basis van bestaande bronpassages.

### 6. Controleer de oorspronkelijke bron

Open het oorspronkelijke document, de documentversie of de relevante passage om de informatie te controleren.

### 7. Stel vervolgvragen

Gebruik gesprekken om verder te zoeken binnen de beschikbare kennis.

### Wat NotitiaBase niet doet

NotitiaBase is geen generatieve AI-chatbot.

Het platform:

- Genereert geen nieuwe feiten met een taalmodel.
- Gebruikt geen externe AI-dienst voor het beantwoorden van vragen.
- Beschikt niet automatisch over informatie die niet in de beschikbare kennisbronnen aanwezig is.
- Garandeert niet dat ieder antwoord volledig of inhoudelijk juist is.

De kwaliteit van antwoorden is afhankelijk van de beschikbare broninformatie, de kwaliteit van documenten, de zoekvraag en de instellingen van de antwoordmachine.

## Functionaliteiten

### Kennismanagement

- Meerdere kennisbanken.
- Werkruimtes voor teams en afdelingen.
- Organisatie van kennis per onderwerp.
- Documentbeheer.
- Documentversies.
- Documentarchivering.
- Eigenaarschap van kennisbanken.
- Ledenbeheer.
- Deelrechten en toegangsrechten.
- Kennisgraaf voor relaties tussen onderwerpen.

### Zoeken en antwoorden

- Eigen zoekmachine.
- Eigen antwoordmachine.
- Zoeken binnen documentpassages.
- Vraaggestuurde kennisontsluiting.
- Gesprekken met vervolgvragen.
- Controleerbare antwoorden.
- Letterlijke bronpassages.
- Klikbare bronverwijzingen.
- Verwijzingen naar documentversies.
- Configureerbare antwoordsjablonen.
- Benchmarking van zoekkwaliteit.

### Documentimport

- Importeren van bestaande documenten.
- Ondersteuning voor verschillende Office-formaten.
- Importeren van PDF-documenten met tekstlaag.
- Importeren van gestructureerde gegevens.
- Importeren van webdocumenten.
- Importeren van e-mailbestanden.

### Integraties

- Website-import en crawling.
- Atlassian Confluence.
- Atlassian Jira.
- MediaWiki.
- RSS en Atom.
- WebDAV.
- REST-bronnen.
- Geplande synchronisatie.
- Beheer van connectors.
- Synchronisatiegeschiedenis.
- Archiveren van geïmporteerde documenten.

### Gebruikersbeheer

- Centraal gebruikersbeheer.
- Gebruikersrollen.
- Toegangsrechten.
- Organisatiegebonden rechtenbeleid.
- Meerdere gebruikers tegelijkertijd aanmaken.
- Uitnodigingen per e-mail.
- Tijdelijke startwachtwoorden.
- Activeren en deactiveren van accounts.
- Centraal gebruikerslicentiebeheer.

### Authenticatie

- Lokale gebruikersaccounts.
- LDAP.
- AD FS.
- SAML.
- OpenID Connect (OIDC).
- Tweestapsverificatie.
- Verplichte tweestapsverificatie.

### Systeembeheer

- Centrale beheeromgeving.
- Systeemstatus.
- Taakbeheer.
- Auditlogging.
- Beheer van gebruikerslicenties.
- Beheer van connectors.
- Benchmarking van zoekkwaliteit.
- Ingebouwde updater.
- Databasebackups tijdens updates.
- Herstelmechanisme voor applicatiebestanden.

### Beveiliging

- Rolgebaseerde toegangsrechten.
- Rechtenbeleid per organisatie.
- Tweestapsverificatie.
- Versleutelde opslag van koppelingsgegevens.
- Auditregistratie.
- HTTPS-ondersteuning.
- SHA-256-controle van updatepakketten.
- Optionele beveiliging van de initiële installatie.

## Ondersteunde bestandsformaten

NotitiaBase ondersteunt verschillende gangbare bestandsformaten.

| Categorie | Bestandsformaten |
|---|---|
| Tekstbestanden | TXT |
| Markdown | MD |
| Microsoft Word | DOCX |
| Microsoft Excel | XLSX |
| Microsoft PowerPoint | PPTX |
| PDF-documenten | PDF met tekstlaag |
| Tabellen | CSV |
| Gestructureerde gegevens | JSON, XML |
| Webdocumenten | HTML |
| E-mail | EML |

Voor PDF-documenten is een beschikbare tekstlaag vereist. Gescande documenten zonder tekstlaag moeten vooraf worden voorzien van tekstherkenning (OCR).

Afhankelijk van het bestandsformaat kunnen aanvullende PHP-extensies nodig zijn.

## Integraties en connectors

NotitiaBase kan bestaande informatiebronnen ontsluiten zonder dat alle informatie handmatig opnieuw hoeft te worden ingevoerd.

| Integratie | Toepassing |
|---|---|
| Atlassian Confluence | Kennisbanken, documentatie en pagina's |
| Atlassian Jira | Issues, projectinformatie en beheerkennis |
| MediaWiki | Wiki's en kennisartikelen |
| Websites | Webpagina's en online documentatie |
| RSS | Nieuws en informatiefeeds |
| Atom | Gestructureerde informatiefeeds |
| WebDAV | Externe documentopslag |
| REST | Eigen en externe informatiebronnen |

Connectors kunnen worden beheerd vanuit NotitiaBase en ondersteunen, afhankelijk van de bron, geplande synchronisatie.

Bij het verwijderen van een connector kunnen bestaande geïmporteerde documenten behouden blijven of worden verplaatst naar het archief.

## Licentiemodel

### Eén platform. Alle functionaliteiten.

NotitiaBase kent geen beperkte gratis editie, afzonderlijke Enterprise-editie of betaalde functiemodules.

Iedere installatie biedt toegang tot hetzelfde volledige kennisplatform.

Het enige verschil tussen gratis en betaalde gebruikerscapaciteit is het aantal beschikbare gebruikerslicenties.

### Gratis starten

NotitiaBase is gratis te gebruiken met maximaal 15 gebruikers.

Alle functionaliteiten zijn inbegrepen, waaronder zakelijke authenticatiemethoden, connectors, gebruikersbeheer, beveiliging en de volledige zoek- en antwoordmachine.

### Uitbreiden wanneer dat nodig is

Heeft jouw organisatie meer dan 15 gebruikers nodig? Dan kan de gebruikerscapaciteit worden uitgebreid met aanvullende licenties.

Je hoeft hiervoor niet over te stappen naar een andere producteditie of een nieuwe installatie uit te voeren.

| Functionaliteit | Gratis | Met aanvullende licenties |
|---|:---:|:---:|
| Gebruikers | Maximaal 15 | Uitbreidbaar |
| Kennisbanken | ✓ | ✓ |
| Werkruimtes | ✓ | ✓ |
| Zoekmachine | ✓ | ✓ |
| Antwoordmachine | ✓ | ✓ |
| Documentimport | ✓ | ✓ |
| Connectors | ✓ | ✓ |
| Kennisgraaf | ✓ | ✓ |
| Gesprekken | ✓ | ✓ |
| LDAP | ✓ | ✓ |
| AD FS | ✓ | ✓ |
| SAML | ✓ | ✓ |
| OpenID Connect | ✓ | ✓ |
| Tweestapsverificatie | ✓ | ✓ |
| Auditlogging | ✓ | ✓ |
| Gebruikersbeheer | ✓ | ✓ |
| Rechtenbeheer | ✓ | ✓ |
| Ingebouwde updater | ✓ | ✓ |
| Self-hosted installatie | ✓ | ✓ |
| Alle overige functionaliteiten | ✓ | ✓ |

### Gebruikerslicenties beheren

Gebruikerslicenties worden centraal beheerd via **Beheer → Licenties**.

Iedere actieve gebruiker heeft een beschikbare gebruikerslicentie nodig.

Wanneer alle beschikbare licenties in gebruik zijn, kunnen aanvullende licenties worden toegevoegd of bestaande licenties worden vrijgegeven.

Het deactiveren van een gebruikersaccount geeft de bijbehorende licentie vrij.

**Dezelfde software. Dezelfde mogelijkheden. Alleen meer gebruikers.**

## Systeemvereisten

NotitiaBase is ontwikkeld voor gangbare PHP-webhostingomgevingen.

### Minimale softwarevereisten

| Onderdeel | Vereiste |
|---|---|
| PHP | 8.3 of 8.4 |
| MySQL | 8.0 of hoger |
| MariaDB | 10.11 of hoger |
| Webserver | Apache of Nginx |
| Verbinding | HTTPS |
| Zoekserver | Niet vereist |
| Node.js | Niet vereist |
| AI-infrastructuur | Niet vereist |
| GPU | Niet vereist |

MySQL en MariaDB zijn alternatieven. Je hebt slechts één van beide databasesystemen nodig.

### Verplichte PHP-extensies

- `pdo_mysql`
- `mbstring`
- `fileinfo`
- `json`

### Aanbevolen PHP-extensies

- `intl`
- `dom`
- `libxml`
- `curl`
- `openssl`
- `zlib`
- `zip`

### Aanvullende vereisten per functionaliteit

| Functionaliteit | Benodigde extensies |
|---|---|
| Automatische updates | curl en zlib of zip |
| HTML- en XML-import | dom en libxml |
| Office-documentimport | dom en zip |
| Website-import | curl |
| Externe connectors | curl |
| Internationale tekstverwerking | intl |

De ingebouwde installatieomgeving controleert automatisch de beschikbare PHP-extensies en systeemvereisten.

### Apache

Bij gebruik van Apache zijn de volgende instellingen vereist voor de meegeleverde `.htaccess`-configuratie:

- `mod_rewrite`
- `AllowOverride All`

### Nginx

Bij gebruik van Nginx moeten URL-routing en toegangsbeperkingen worden geconfigureerd in de webserverconfiguratie.

Nginx verwerkt geen `.htaccess`-bestanden.

### Hardware

De benodigde hoeveelheid geheugen, opslagruimte en processorkracht is afhankelijk van:

- Het aantal gebruikers.
- Het aantal kennisbanken.
- Het aantal documenten.
- De grootte van geïmporteerde bestanden.
- Het aantal gelijktijdige zoekopdrachten.
- De frequentie van synchronisaties.

NotitiaBase vereist geen gespecialiseerde AI-hardware.

## Installatie

### Stap 1 — Download NotitiaBase

Download het nieuwste installatiepakket via:

**[GitHub Releases](https://github.com/rorymeijer/notitiabase-releases/releases/latest)**

Iedere release bevat:

- `notitiabase-X.Y.Z.zip`
- `notitiabase-X.Y.Z.zip.sha256`

Het ZIP-bestand bevat het volledige installatiepakket, inclusief de benodigde PHP-dependencies.

Composer is niet vereist op de doelomgeving.

### Stap 2 — Controleer de download

Controleer bij voorkeur de SHA-256-controlesom van het installatiepakket voordat je het uitpakt.

Vergelijk de berekende SHA-256-waarde met de waarde uit het bijbehorende `.sha256`-bestand.

### Stap 3 — Pak het installatiepakket uit

Pak het ZIP-bestand uit en upload de bestanden naar je hostingomgeving.

Zorg ervoor dat verborgen bestanden, waaronder `.htaccess`, worden meegenomen.

### Stap 4 — Configureer de documentroot

Configureer de documentroot van het domein of subdomein naar de map `public/`.

Alleen de inhoud van de publieke map hoort rechtstreeks via de webserver bereikbaar te zijn.

Applicatiebestanden, configuratiebestanden en interne opslag mogen niet rechtstreeks via het internet toegankelijk zijn.

Wanneer je hostingprovider een vaste webroot gebruikt, zoals `public_html/`, plaats dan de publieke bestanden daarin en de overige applicatiemappen buiten de webroot, overeenkomstig de installatie-instructies.

### Stap 5 — Start de installatie

Open in je browser:

`https://jouw-domein/install.php`

De installatieomgeving controleert onder andere:

- De PHP-versie.
- De beschikbare PHP-extensies.
- De databaseverbinding.
- De hostingomgeving.
- HTTPS.
- De benodigde bestandsrechten.

### Stap 6 — Configureer de database

Vul de databasegegevens in:

- Databasehost.
- Databasenaam.
- Databasegebruiker.
- Databasewachtwoord.

Wanneer de database nog niet bestaat, kan NotitiaBase deze aanmaken als de databasegebruiker hiervoor voldoende rechten heeft.

### Stap 7 — Maak een beheerdersaccount aan

Maak tijdens de installatie het eerste beheerdersaccount aan.

Gebruik een sterk en uniek wachtwoord.

### Stap 8 — Rond de installatie af

Volg de resterende stappen van de installatieomgeving.

Configureer vervolgens de cron- of webcronopdracht die na de installatie wordt getoond.

NotitiaBase is daarna klaar voor gebruik.

### Beveiligde initiële installatie

Om te voorkomen dat een ongeautoriseerde bezoeker de installatie start, kan vooraf het volgende bestand worden aangemaakt:

`storage/install.key`

Plaats hierin een willekeurig geheim van minimaal 24 tekens.

## Docker

NotitiaBase kan worden uitgevoerd in een Docker-omgeving met PHP, Apache of een andere geschikte webserver en MySQL of MariaDB.

### Aandachtspunten

- Configureer de documentroot naar de map `public/`.
- Zorg voor persistente opslag van applicatiegegevens.
- Gebruik persistente databaseopslag.
- Configureer de vereiste PHP-extensies.
- Zorg voor correcte bestandsrechten.
- Maak regelmatig backups.
- Configureer HTTPS via de webserver of reverse proxy.

### Ingebouwde updater gebruiken

Wanneer je de ingebouwde updater gebruikt, moeten de benodigde applicatiebestanden schrijfbaar zijn voor het PHP-proces.

Mount de betreffende applicatiebestanden niet als read-only wanneer deze door de updater moeten kunnen worden gewijzigd.

Beperk schrijfrechten waar mogelijk tot de bestanden en mappen waarvoor deze noodzakelijk zijn.

### Immutable containers

Wanneer je applicatiecode uitsluitend read-only wilt aanbieden, kun je updates uitvoeren door een nieuwe release uit te pakken of een nieuw containerimage te bouwen.

Zorg ervoor dat bestaande gegevens en configuratie behouden blijven en dat eventuele databasemigraties correct worden uitgevoerd.

## Reverse proxy

NotitiaBase kan achter een reverse proxy worden uitgevoerd, waaronder:

- Caddy.
- Nginx.
- Apache.
- Traefik.

Bij HTTPS-terminatie op de reverse proxy moet de oorspronkelijke HTTPS-status correct worden doorgegeven aan de applicatie.

Hiervoor wordt doorgaans de header `X-Forwarded-Proto` gebruikt.

Bij Apache kan, indien passend binnen de proxyconfiguratie, de volgende lokale aanvulling worden gebruikt:

    # Lokale aanvullingen (behouden door de updater)
    SetEnvIf X-Forwarded-Proto "^https$" HTTPS=on

NotitiaBase ondersteunt daarnaast proxyconfiguratie via:

`storage/proxy.json`

Vertrouw forwarded headers uitsluitend wanneer deze afkomstig zijn van een vertrouwde reverse proxy. Voorkom dat externe gebruikers rechtstreeks vervalste forwarded headers kunnen aanbieden aan de applicatie.

## Updates

NotitiaBase beschikt over een ingebouwde updater waarmee nieuwe releases vanuit de beheeromgeving kunnen worden geïnstalleerd.

### Bijwerken vanuit de beheeromgeving

Ga naar:

**Beheer → Updates**

Selecteer de gewenste beschikbare update en volg de instructies.

De updater:

1. Controleert beschikbare releases.
2. Downloadt het installatiepakket.
3. Controleert de SHA-256-controlesom.
4. Maakt een databasebackup.
5. Installeert de nieuwe applicatiebestanden.
6. Voert benodigde databasemigraties uit.
7. Ondersteunt het terugzetten van applicatiebestanden wanneer een update mislukt.

Een GitHub-token is hiervoor niet vereist.

### Bijwerken via de commandline

Wanneer SSH-toegang beschikbaar is, kan de updater ook worden gestart vanuit de hoofdmap van de installatie:

    php bin/update.php run

### Backups

Maak voorafgaand aan belangrijke updates altijd een onafhankelijke backup van:

- De database.
- De applicatiebestanden.
- De configuratiebestanden.
- De interne opslag.
- Geïmporteerde documenten.

De ingebouwde updatebackup is geen vervanging voor een volledige backup- en herstelstrategie.

### Downgrades

Niet iedere versie kan zonder aanvullende handelingen worden teruggezet naar een eerdere versie.

Databasemigraties kunnen wijzigingen bevatten die niet compatibel zijn met oudere releases.

Controleer daarom altijd de releasenotes en eventuele minimale downgradeversie voordat je een downgrade uitvoert.

## Beveiliging en privacy

NotitiaBase is ontworpen voor organisaties die zelf controle willen houden over hun informatievoorziening.

### Eigen infrastructuur

De kennisbanken, documenten en antwoordmachine draaien binnen de eigen hostingomgeving.

De organisatie bepaalt zelf:

- Waar gegevens worden opgeslagen.
- Wie toegang heeft tot de informatie.
- Hoe de infrastructuur wordt beveiligd.
- Hoe backups worden uitgevoerd.
- Welke externe koppelingen worden gebruikt.
- Welke authenticatiemethoden worden toegestaan.

### Geen externe AI-verwerking

NotitiaBase gebruikt geen externe generatieve AI-dienst voor het verwerken van vragen of het samenstellen van antwoorden.

Documenten worden voor deze functionaliteit niet naar een externe AI-aanbieder verzonden.

### Externe communicatie

Afhankelijk van de gebruikte functionaliteiten kan NotitiaBase communiceren met externe systemen.

Dit kan bijvoorbeeld plaatsvinden bij:

- Het downloaden van updates.
- Website-import.
- Externe connectors.
- Externe authenticatiediensten.
- Het verzenden van e-mailuitnodigingen.

Self-hosted betekent daarom niet automatisch dat een installatie volledig zonder netwerkverkeer functioneert.

### Toegangsbeheer

NotitiaBase biedt functionaliteiten voor:

- Gebruikersbeheer.
- Rollen en toegangsrechten.
- Organisatiegebonden rechtenbeleid.
- Tweestapsverificatie.
- Zakelijke authenticatiemethoden.
- Auditlogging.

### Verantwoordelijkheid van de beheerder

De beheerder van de installatie blijft verantwoordelijk voor:

- Veilige serverconfiguratie.
- Tijdige beveiligingsupdates.
- HTTPS-certificaten.
- Databasebeveiliging.
- Bestandsrechten.
- Backups en herstelprocedures.
- Correcte inrichting van toegangsrechten.
- Beveiliging van externe koppelingen.
- Naleving van toepasselijke wet- en regelgeving.

Het gebruik van NotitiaBase maakt een organisatie niet automatisch AVG-compliant of gecertificeerd volgens een beveiligingsstandaard.

## Veelgestelde vragen

### Is NotitiaBase gratis?

Ja. NotitiaBase is gratis te gebruiken met maximaal 15 gebruikers.

Alle functionaliteiten zijn beschikbaar binnen deze gebruikerscapaciteit.

### Zijn er betaalde functionaliteiten?

Nee. NotitiaBase kent geen betaalde functiemodules of beperkte gratis editie.

Alleen aanvullende gebruikerscapaciteit is betaald.

### Heb ik een Enterprise-licentie nodig voor SAML of LDAP?

Nee. Alle ondersteunde authenticatiemethoden zijn ook beschikbaar binnen de gratis gebruikerscapaciteit.

### Kan ik NotitiaBase commercieel gebruiken?

NotitiaBase is bedoeld voor professioneel gebruik door organisaties en particulieren. Het gebruik is onderworpen aan de toepasselijke softwarelicentievoorwaarden.

### Gebruikt NotitiaBase AI?

NotitiaBase gebruikt geen generatieve AI of externe taalmodellen voor het samenstellen van antwoorden.

Het platform beschikt over een eigen deterministische zoek- en antwoordmachine.

### Heb ik een OpenAI- of andere AI-API-sleutel nodig?

Nee.

### Heb ik een aparte zoekserver nodig?

Nee. Een afzonderlijke Elasticsearch-, OpenSearch- of andere zoekserver is niet vereist.

### Heb ik een GPU nodig?

Nee. NotitiaBase vereist geen gespecialiseerde AI-hardware.

### Kan NotitiaBase op gewone webhosting draaien?

Ja, mits de hostingomgeving voldoet aan de systeemvereisten.

### Heb ik SSH-toegang nodig?

Nee. NotitiaBase beschikt over een webgebaseerde installatieomgeving en ingebouwde updater.

Afhankelijk van de hostingomgeving kan SSH-toegang wel handig zijn voor beheer en probleemoplossing.

### Kan ik NotitiaBase in Docker draaien?

Ja. NotitiaBase kan worden uitgevoerd binnen een geschikte Docker-omgeving.

### Kan ik mijn bestaande Confluence- of Jira-informatie gebruiken?

Ja. NotitiaBase beschikt over connectors voor Confluence en Jira.

### Kan ik PDF-documenten importeren?

Ja, mits de PDF-documenten beschikken over een bruikbare tekstlaag.

### Kan ik meerdere kennisbanken aanmaken?

Ja. NotitiaBase ondersteunt meerdere kennisbanken en werkruimtes.

### Kan ik later meer gebruikers toevoegen?

Ja. De gebruikerscapaciteit kan worden uitgebreid met aanvullende licenties.

### Moet ik opnieuw installeren wanneer ik aanvullende licenties aanschaf?

Nee. Aanvullende gebruikerslicenties kunnen worden beheerd binnen de bestaande installatie.

### Is NotitiaBase open source?

Nee. NotitiaBase is propriëtaire software.

Deze openbare GitHub-repository wordt gebruikt voor de distributie van releasepakketten en bijbehorende informatie. De broncode wordt niet openbaar beschikbaar gesteld via deze repository.

### Zijn mijn antwoorden altijd correct?

Nee. Antwoorden zijn gebaseerd op de beschikbare broninformatie.

Onvolledige, verouderde of onjuiste bronnen kunnen leiden tot onvolledige of onjuiste antwoorden. Gebruikers kunnen daarom altijd de oorspronkelijke bron raadplegen.

## Ontwikkeling en releases

NotitiaBase wordt actief ontwikkeld.

Nieuwe functionaliteiten, verbeteringen, beveiligingsverbeteringen en bugfixes worden beschikbaar gesteld via GitHub Releases.

De huidige ontwikkelreeks is 0.9.x.

### Releasepakketten

Iedere release wordt gepubliceerd met een versietag in het formaat:

`vX.Y.Z`

Een release bevat:

| Bestand | Omschrijving |
|---|---|
| `notitiabase-X.Y.Z.zip` | Volledig installatiepakket |
| `notitiabase-X.Y.Z.zip.sha256` | SHA-256-controlesom |

De automatisch door GitHub gegenereerde Source Code-archieven zijn niet de installatiepakketten van NotitiaBase.

Gebruik voor installatie altijd het bijbehorende `notitiabase-X.Y.Z.zip`-bestand.

### Releasenotes

De releasenotes bevatten informatie over:

- Nieuwe functionaliteiten.
- Verbeteringen.
- Bugfixes.
- Databasemigraties.
- Compatibiliteit.
- Eventuele downgradebeperkingen.
- Aandachtspunten bij installatie en updates.

**[Bekijk de nieuwste release](https://github.com/rorymeijer/notitiabase-releases/releases/latest)**

**[Bekijk de volledige releasegeschiedenis](https://github.com/rorymeijer/notitiabase-releases/releases)**

## Softwarelicentie

NotitiaBase is propriëtaire software.

Alle rechten zijn voorbehouden aan de rechthebbende.

De beschikbaarheid van gratis gebruikerslicenties betekent niet dat NotitiaBase open source is.

Het gebruik van NotitiaBase is onderworpen aan de toepasselijke softwarelicentievoorwaarden.

Deze repository dient als distributiekanaal voor releasepakketten en productinformatie. De broncode van NotitiaBase wordt niet openbaar beschikbaar gesteld via deze repository.

## English summary

**Your knowledge. Your infrastructure. Your control.**

NotitiaBase is a professional self-hosted knowledge management platform that enables organizations to collect, organize, search and access their information through a centralized environment.

NotitiaBase includes its own deterministic search and answer engine. Answers are composed of existing source passages and include references to the original documents and document versions.

No generative AI, external language models or external search services are required.

### Key features

- Self-hosted knowledge management.
- Multiple knowledge bases and workspaces.
- Deterministic search and answer engine.
- Verifiable answers with source references.
- Document import.
- External connectors.
- Knowledge graph.
- User and permission management.
- LDAP, AD FS, SAML and OpenID Connect.
- Two-factor authentication.
- Audit logging.
- Built-in updater.
- PHP and MySQL/MariaDB-based architecture.

### One platform. All features.

NotitiaBase is free for up to 15 users.

All features are included. There are no restricted free editions, premium feature modules or feature-based paywalls.

Additional licenses are only required when more user capacity is needed.

### Requirements

- PHP 8.3 or 8.4.
- MySQL 8.0+ or MariaDB 10.11+.
- Apache or Nginx.
- HTTPS.

### Installation

1. Download the latest NotitiaBase release package.
2. Extract the ZIP archive.
3. Upload the files to your hosting environment.
4. Configure the document root to point to `public/`.
5. Open `/install.php`.
6. Follow the installation wizard.

The application interface and primary documentation are in Dutch.

NotitiaBase is proprietary software. This repository distributes release packages and does not provide public access to the application source code.

**[Download the latest release](https://github.com/rorymeijer/notitiabase-releases/releases/latest)**

---

# NotitiaBase

**Jouw kennis. Jouw infrastructuur. Jouw controle.**

Professioneel kennismanagement. Zonder generatieve AI. Zonder betaalmuur voor functionaliteiten.

**Gratis starten met 15 gebruikers. Groeien wanneer jij dat wilt.**

[Download NotitiaBase](https://github.com/rorymeijer/notitiabase-releases/releases/latest) · [Releases](https://github.com/rorymeijer/notitiabase-releases/releases)

Copyright © 2026 Rory Meijer — All rights reserved.
