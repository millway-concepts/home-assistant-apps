# Dirigo

Beheer voor de muziekvereniging: instrumenten, uitleningen, onderhoud, meldingen van leden en bladmuziek. De app bestaat uit PocketBase met de Dirigo-PWA. (Home Assistant noemt add-ons sinds 2026 "apps".)

De data staat in `/data/pb_data` en gaat mee in de back-ups van Home Assistant (tijdens de back-up stopt de app even).

## Installeren

De image van Dirigo staat privé op `ghcr.io`. Home Assistant heeft daarom eerst een token nodig om hem te mogen downloaden.

1. Maak in GitHub een klassiek token (Personal access token, classic) met alleen het recht `read:packages`. Geef het geen andere rechten.
2. Voeg in Home Assistant, bij de registries van de app-winkel, een registry toe voor `ghcr.io` met je GitHub-gebruikersnaam en dat token.
3. Voeg in de app-winkel deze repository toe: `https://github.com/millway-concepts/home-assistant-apps`
4. Installeer **Dirigo**, vul de opties in en start de app.

Bewaar het token niet in een bestand of chat.

Is het token verlopen of ingetrokken, dan blijft de app gewoon draaien en blijft de data staan. Downloaden mislukt dan wel: bijwerken, opnieuw installeren en terugzetten op een nieuw systeem. Home Assistant gebruikt het token voor alles van `ghcr.io`, dus mogelijk mislukken ook updates van Home Assistant zelf en van andere apps.

Noteer daarom de verloopdatum en vervang het token op tijd bij de registry. Gebruik je Dirigo niet meer, verwijder dan de registry.

## Bijwerken

**Maak vóór elke update een back-up** van Dirigo via de back-ups van Home Assistant. Een update kan de database aanpassen. Terug naar een oudere versie kan daarom alleen door die back-up terug te zetten.

Wat er nieuw is, lees je in de changelog bij de update.

## Opties

| Optie | Betekenis |
| --- | --- |
| `socie_api_key` | API-key van de Socie-community, met het recht Members. Voor secties en voor rollen uit Socie-groepen is ook het recht Groups nodig. Leeg = geen ledensync. |
| `reminder_days_ahead` | Zoveel dagen vooruit waarschuwen voor onderhoud (standaard 30). |

## Eerste inrichting

1. Start de app en open het logboek. PocketBase toont een link om de eerste superuser aan te maken; vervang daarin het adres door `http://<ip-van-home-assistant>:8200`.
2. In het beheer (`/_/`) onder *Settings*:
   - *Application*: zet de **Application URL** op het publieke `https`-adres (gebruikt in mails, ook voor de inlogknop, en bij het versturen van berichten naar telefoons).
   - *Mail settings*: vul de SMTP-gegevens en het afzenderadres in (nodig voor inlogcodes en herinneringen). De teksten van de inlogmail en de mail over een nieuw toestel staan in Dirigo zelf; wat je daarvoor in de collectie `users` invult, gebruikt PocketBase alleen als de opmaak van Dirigo mislukt. De logo's in de mails komen van de Application URL; die moet dus van buitenaf bereikbaar zijn.
   - *Application → User IP proxy headers*: stel `X-Forwarded-For` in, zodat PocketBase het echte IP-adres achter Nginx Proxy Manager ziet.
   - Zet de app pas open voor internet als je het beheer hebt afgeschermd, zie [Beheer afschermen](#beheer-afschermen).
3. Draai de eerste ledensync: in het beheer of met `POST /api/app/socie-sync` als superuser.
4. Elk actief lid uit Socie kan inloggen, ziet de eigen geleende instrumenten en die de eigen sectie deelt, kan daar een probleem voor melden en ziet bij Mijn muziek het huidige programma. Rollen geven meer en zijn te combineren: `applicatiebeheerder` (gebruikers, rollen, secties en de algemene instellingen), `instrumentbeheerder` (instrumenten, uitleningen, onderhoud en meldingen), `bladmuziekbeheerder` (stukken, partijen, programma's en stemmen) en `bestuur` (de instrumenten en de bladmuziek inzien). Geef in de collectie `users`, bij `manual_roles`, de eerste persoon zelf een rol, met in elk geval `applicatiebeheerder`. Het veld `roles` rekent Dirigo zelf uit; wijzig je dat, dan krijg je een foutmelding. Daarna stelt een applicatiebeheerder rollen in de app in, bij Instellingen → Leden. Wijs er het liefst twee aan. Ieder lid heeft in Socie een eigen e-mailadres nodig: delen twee leden een adres, dan kan er maar één inloggen.
5. Deelt een sectie instrumenten, zoals het slagwerk? Maak er in Socie een groep voor en zet de leden erin. Na de volgende ledensync (elk uur) maakt een applicatiebeheerder in de app de sectie aan, bij Instellingen → Leden → Secties, en kiest die groep. Dirigo kan ook secties voorstellen die bij jullie soort orkest horen; dat soort kies je bij Instellingen → Algemeen. Een instrumentbeheerder kiest daarna bij elk instrument onder "Gedeeld door" de sectie.
6. Stel bij Instellingen → Algemeen de naam van het orkest in en kies eventueel een logo. Zijn het bestuur, de instrumentencommissie of de beheerders van de bladmuziek ook groepen in Socie, koppel die dan bij Instellingen → Leden → **Rollen uit Socie** aan de rol Bestuur, Instrumentbeheerder of Bladmuziekbeheerder. Leden van de groep krijgen de rol, en verliezen die als ze de groep verlaten. Een rol die je met de hand hebt gegeven, blijft. Houdt iemand daardoor geen rol voor de instrumenten over, dan gaat het vinkje voor herinneringen uit; komt de rol terug, dan moet je het opnieuw aanzetten. Applicatiebeheerder komt nooit uit een groep.

### Geen applicatiebeheerder meer?

Verdwijnt de laatste applicatiebeheerder uit Socie, dan schakelt de ledensync dat account uit en meldt dat in het logboek. Open dan het beheer (`/_/`) op je eigen netwerk, zoek in de collectie `users` een actief lid op en geef het bij `manual_roles` de rol `applicatiebeheerder`.

## Berichten op de telefoon

Dirigo kan een bericht sturen naar een telefoon, tablet of computer:

- instrumentbeheerders bij een nieuwe melding en bij een verzoek om een melding in te trekken;
- een lid als een beheerder reageert op de melding of de status wijzigt;
- alle leden als er nieuwe bladmuziek klaarstaat. Wie geen berichten heeft aangezet, krijgt daarover de volgende ochtend een mail.

Over wat je zelf doet, krijg je geen bericht. Een bericht kan ongeveer een minuut op zich laten wachten. Het is een extra: de dagelijkse mail en de schermen in de app blijven zoals ze zijn. Op het vergrendelscherm staan alleen een titel en bij een melding het instrument (nummer en soort), nooit een naam, omschrijving, reactie of reden.

### Aanzetten

Iedereen doet dit zelf, op elk toestel apart:

1. Open Dirigo en kies in het gebruikersmenu (rechtsboven) **Berichten op dit toestel**.
2. Tik op **Aanzetten** en geef toestemming als het toestel daarom vraagt.
3. Tik op **Proefbericht sturen** om te controleren of het aankomt.

Een instrumentbeheerder ziet daarna op het app-icoon ook hoeveel meldingen er open staan, als Dirigo als app is geïnstalleerd op een iPhone, iPad of computer. Android kent zo'n teller niet. Handelt een ander een melding af, dan klopt de teller weer zodra je Dirigo opent.

Uitzetten kan op hetzelfde scherm. Uitloggen zet de berichten op dat toestel ook uit, net als inloggen door iemand anders. Per persoon werken hoogstens 10 toestellen; komt er een bij, dan vervalt het toestel dat het langst niet is gebruikt.

### iPhone en iPad

Hier werkt het alleen vanaf het beginscherm, met iOS of iPadOS 16.4 of nieuwer:

1. Open Dirigo in Safari en tik op de deelknop. Zie je die niet, tik dan eerst op de drie puntjes.
2. Kies **Zet op beginscherm**.
3. Open Dirigo vanaf het beginscherm, log opnieuw in en zet daar de berichten aan.

### Wat de server nodig heeft

- De **Application URL** (zie Eerste inrichting) staat op het publieke `https`-adres.
- De server kan via `https` naar buiten, naar de pushdiensten van Google (`fcm.googleapis.com`), Apple (`*.push.apple.com`), Mozilla (`*.push.services.mozilla.com`) en Microsoft (`*.notify.windows.com`). Naar andere adressen stuurt Dirigo geen berichten; gebruikt een browser een andere dienst, dan meldt het scherm dat dit toestel geen berichten kan ontvangen.

Blokkeert een toestel berichten, sta ze dan weer toe in de instellingen van het toestel of de browser.

## Rapportages

Instrumentbeheerders en bestuur vinden onder Instrumenten → **Rapportages** vaste rapporten:

| Groep | Rapporten |
| --- | --- |
| Overzicht | Jaaroverzicht, Ontbrekende gegevens |
| Bezit | Aantal per soort, Waarde en verzekering, Leeftijd en vervanging, Aangekocht en afgevoerd, Inventarislijst per plek |
| Uitlening | Wie heeft wat, Leningen per jaar, Niet gebruikt, Afspraken, Achteruitgang |
| Onderhoud en meldingen | Gepland onderhoud, Zonder planning, Onderhoudskosten, Meldingen |

Bij een rapport over een periode kies je bovenaan het jaar; bij Gepland onderhoud ook de komende 12 maanden. Met **Afdrukken** druk je het rapport af via de browser of bewaar je het als pdf, met een kop met het logo en de naam uit Instellingen → Algemeen. Met **Exporteren** bewaar je een tabel als CSV.

De Inventarislijst per plek, Wie heeft wat en Afspraken bevatten namen van leners en zijn alleen voor intern gebruik. Let daar ook op bij het doorsturen van een afdruk of bestand.

### Zo tellen de cijfers

- Wat niet is ingevuld, is onbekend en telt niet als nul. Bij een waarde, kosten of bouwjaar betekent 0 ook onbekend. Onder een tabel staat hoeveel er ontbreekt; Ontbrekende gegevens laat zien waar je kunt aanvullen.
- Afgevoerde instrumenten tellen niet mee in de cijfers over vandaag (behalve bij een ontbrekende afvoerdatum). In de cijfers over een jaar zie je ze wel terug.
- Kies je bij een instrument de status Afgevoerd, dan vul je een **Afvoerdatum** (standaard vandaag) en eventueel een **Reden** in. Instrumenten die al waren afgevoerd, houden een lege datum tot je die invult. Vul de echte datum in, of laat hem leeg als je die niet weet: een geraden datum kan de cijfers van een voorbij jaar veranderen.
- De stand aan het eind van een jaar (bezit, waarde en staat) komt uit wat Dirigo bij elke wijziging bewaart. Van jaren die vóór versie 0.29.0 zijn afgelopen, is die stand er niet. De stand op 31 december is wat op die dag was ingevuld. Vul waarde en staat dus in vóór het jaar om is: later invullen verandert dat jaar niet meer.
- Dirigo kent per instrument één volgende onderhoudsdatum. Een tweede beurt in dezelfde periode staat dus niet bij Gepland onderhoud. De geschatte kosten komen uit eerder onderhoud.

## Bladmuziek

Een bladmuziekbeheerder legt hier alle stukken vast, met de partituur en de partijen als pdf. Het bestuur kan zoeken en openen. Leden zien bij Mijn muziek de stukken uit het huidige programma, zie [Programma's en leden](#programmas-en-leden).

1. Geef iemand de rol **Bladmuziekbeheerder**, bij Instellingen → Leden, of koppel een Socie-groep aan die rol onder **Rollen uit Socie**.
2. Loop bij Instellingen → Bladmuziek → **Stemmen** de lijst na. Die begint met de stemmen van een brassband; de volgorde bepaalt hoe de partijen bij een stuk staan. Een stem die in gebruik is, kun je niet verwijderen.
3. Kies **Nieuw stuk**. Alleen de titel is verplicht. Bij componist, arrangeur en uitgever stelt Dirigo namen voor die je eerder hebt ingevuld.
4. Kies meer pdf's tegelijk, hoogstens 20 MB per bestand. Dirigo stelt een stem voor op basis van de bestandsnaam. Bestanden zonder herkende stem staan bovenaan; opslaan kan pas als elk bestand een stem heeft. Een verkeerde stem herstel je later met het potlood bij het stuk. Eén pdf kan voor meer stemmen zijn, zoals slagwerk 1 en 2 samen. Dirigo haalt dat uit namen als `Solo Cornet 4 & Repiano.pdf`; zelf voeg je er een toe met **Nog een stem**. Hebben jullie aparte partijen voor solocornet 1 tot en met 4, maak dan bij Instellingen → Bladmuziek → Stemmen ook vier stemmen: `Solocornet 1`, `Solocornet 2` enzovoort.

Sneller gaat het met een zip: kies bij Bladmuziek **Uit zip of pdf's** en dan een zip met alle partijen van één stuk, of losse pdf's.

- De titel komt uit de naam van de zip, of uit het begin dat de bestandsnamen gemeen hebben. Namen als `Finlandia - 2nd Cornet.pdf` werken het best; bij `scan0012.pdf` vul je zelf de titel en de stem in.
- Eén zip is één stuk, met hoogstens 100 pdf's. Submappen mogen. Een zip met een wachtwoord moet je eerst uitpakken.
- Bestaat er al een stuk met die titel, dan vraagt Dirigo of je echt een nieuw stuk wilt.

Bij veel bestanden wacht Dirigo af en toe een paar tellen op de server en gaat dan vanzelf verder. Mislukt een bestand, dan blijft alleen dat bestand in de lijst staan en kun je het opnieuw proberen.

### Programma's en leden

1. Kies bij Instellingen → Bladmuziek → **Stemmen** bij elke stem de sectie. Leden zien dan vanzelf de partijen van hun eigen sectie bovenaan. Dat werkt voor secties die aan een Socie-groep zijn gekoppeld, bij Instellingen → Leden → Secties.
2. Speelt iemand een vaste stem, kies die dan bij Instellingen → Bladmuziek → **Stemmen per lid**, of bij Gebruikers op de pagina van die persoon. Die gaat voor de sectie. Het vinkje "Zonder eigen partij" laat zien wie nog geen sectie of stem heeft; zo iemand ziet alle partijen.
3. Maak bij Bladmuziek → **Programma's** een programma en zet de stukken op volgorde. Een nieuw programma is een concept en dat zien leden nooit. Zet je het op Huidig, dan staat het meteen bij Mijn muziek. Er mogen meer programma's tegelijk huidig zijn.
   Leden die berichten hebben aangezet, krijgen dan een pushbericht, zie [Berichten op de telefoon](#berichten-op-de-telefoon). Alle andere actieve leden krijgen de volgende ochtend om 07:00 een mail. Voeg je later iets toe, dan gaat er niet vanzelf een bericht uit; dat doe je met **Leden bericht sturen** bij het programma.
4. Vul bij het programma de datum in, of meer datums als jullie het vaker uitvoeren. De dag na de laatste datum gaat het vanzelf naar Afgelopen. Komt er later een uitvoering bij, voeg dan een datum toe: het staat meteen weer klaar. Leden krijgen daar geen bericht over; dat stuur je zelf met de knop. Een programma zonder datum zet je met de hand op Afgelopen.

Met **Naar muziekapp** (of het icoon met het pijltje) zet een lid een partij in een bladmuziekapp op de telefoon of tablet, zoals MobileSheets of forScore. Kies in het deelmenu de app; staat die er niet bij, kijk dan bij Meer. Vraagt Dirigo om nog een keer te tikken, dan staat het bestand klaar. Wijzig je later een partij in Dirigo, dan verandert het bestand in de muziekapp niet mee.

Een applicatiebeheerder kiest bij Instellingen → Bladmuziek → **Wat leden zien**:

- **Alleen het huidige programma:** zo begint het.
- **Alle programma's:** ook de afgelopen programma's.
- **Het hele archief:** alle stukken met bestanden, ook als ze in geen programma staan of alleen in een concept.

Een wijziging geldt meteen, ook voor een bewaarde link van een pdf. Een pdf die al op een toestel is opgeslagen, blijft daar staan. Leden zien geen kastnummer, uitgever en notities.

Je kunt het adres van een stuk in de WhatsApp-groep plakken. Een lid komt dan, na inloggen, uit bij de eigen partij van dat stuk.

### Ruimte en back-up

De pdf's staan bij de rest van de data en gaan mee in elke back-up. De app staat stil zolang de back-up duurt. Kijk daarom vóór het vullen hoeveel ruimte er vrij is, en daarna hoe lang een back-up duurt.

### Auteursrecht

Dirigo controleert niet of jullie de muziek mogen kopiëren of delen. Dat regelt de vereniging zelf met de uitgever. Let daar vooral op als je leden meer laat zien dan het huidige programma.

## Nginx Proxy Manager

Proxy host: subdomein → `http://homeassistant:8200`, met Let's Encrypt, Force SSL en HTTP/2.

### Beheer afschermen

Het beheer van PocketBase hoort niet op internet. Gebruik het alleen op je eigen netwerk, via `http://<ip-van-home-assistant>:8200/_/`, en scherm het op twee manieren af.

1. **Blokkeer het op het publieke adres.** Zet in Nginx Proxy Manager bij de proxy host, op het tabblad met de eigen Nginx-configuratie (*Advanced*):

   ```nginx
   # PocketBase-beheer alleen via het eigen netwerk (poort 8200)
   location ^~ /_/ { return 404; }
   location = /_ { return 404; }
   location ~* ^/api/collections/(_superusers|pbc_3142635823)(/|$) { return 404; }
   ```

   `pbc_3142635823` is het vaste id van de collectie `_superusers`; de API werkt daar ook mee. Hoofdletters maken voor de API niet uit, vandaar `~*`.
2. **Beperk superusers tot je eigen netwerk.** Vul in het beheer onder *Settings → Application → Superuser IPs* het adres of subnet van je eigen netwerk in, bijvoorbeeld `192.168.1.0/24`. Doe dit vanaf je eigen netwerk en controleer dat het adres dat PocketBase achter *(you)* toont erbinnen valt, anders sluit je jezelf buiten. Stel eerst `X-Forwarded-For` in (zie [Eerste inrichting](#eerste-inrichting)) en laat daar *Use rightmost IP* staan. Verandert je netwerk, pas dan eerst deze lijst aan.

Controleer daarna de blokkade, het liefst van buiten je eigen netwerk (bijvoorbeeld via de hotspot van je telefoon). Deze adressen horen alle vier 404 te geven, terwijl de app zelf gewoon opent:

- `https://<publiek-adres>/_/`
- `https://<publiek-adres>/api/collections/_superusers/auth-methods`
- `https://<publiek-adres>/api/collections/_SUPERUSERS/auth-methods`
- `https://<publiek-adres>/api/collections/pbc_3142635823/auth-methods`
