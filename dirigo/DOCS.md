# Dirigo

Instrumentenbeheer voor de muziekvereniging: instrumenten, uitleningen, onderhoud en meldingen van leden. De app bestaat uit PocketBase met de Dirigo-PWA. (Home Assistant noemt add-ons sinds 2026 "apps".)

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
   - *Application*: zet de **Application URL** op het publieke adres (gebruikt in mails, ook voor de inlogknop).
   - *Mail settings*: vul de SMTP-gegevens en het afzenderadres in (nodig voor inlogcodes en herinneringen). De teksten van de inlogmail en de mail over een nieuw toestel staan in Dirigo zelf; wat je daarvoor in de collectie `users` invult, gebruikt PocketBase alleen als de opmaak van Dirigo mislukt.
   - *Application → User IP proxy headers*: stel `X-Forwarded-For` in, zodat PocketBase het echte IP-adres achter Nginx Proxy Manager ziet.
   - Zet de app pas open voor internet als je het beheer hebt afgeschermd, zie [Beheer afschermen](#beheer-afschermen).
3. Draai de eerste ledensync: in het beheer of met `POST /api/app/socie-sync` als superuser.
4. Elk actief lid uit Socie kan inloggen, ziet de eigen geleende instrumenten en die de eigen sectie deelt, en kan daar een probleem voor melden. Rollen geven meer en zijn te combineren: `applicatiebeheerder` (gebruikers, rollen, secties en de instellingen onder Vereniging), `instrumentbeheerder` (instrumenten, uitleningen, onderhoud en meldingen) en `bestuur` (de instrumenten inzien). Geef in de collectie `users`, bij `manual_roles`, de eerste persoon zelf een rol, met in elk geval `applicatiebeheerder`. Het veld `roles` rekent Dirigo zelf uit; wijzig je dat, dan krijg je een foutmelding. Daarna stelt een applicatiebeheerder rollen in de app in, bij Instellingen → Gebruikers. Wijs er het liefst twee aan. Ieder lid heeft in Socie een eigen e-mailadres nodig: delen twee leden een adres, dan kan er maar één inloggen.
5. Deelt een sectie instrumenten, zoals het slagwerk? Maak er in Socie een groep voor en zet de leden erin. Na de volgende ledensync (elk uur) maakt een applicatiebeheerder in de app de sectie aan, bij Instellingen → Secties, en kiest die groep. Dirigo kan ook secties voorstellen die bij jullie soort orkest horen; dat soort kies je bij Instellingen → Vereniging. Een instrumentbeheerder kiest daarna bij elk instrument onder "Gedeeld door" de sectie.
6. Stel bij Instellingen → Vereniging de naam van het orkest in en kies eventueel een logo. Zijn het bestuur of de instrumentencommissie ook groepen in Socie, koppel die daar dan aan de rol Bestuur of Instrumentbeheerder. Leden van de groep krijgen de rol, en verliezen die als ze de groep verlaten. Een rol die je met de hand hebt gegeven, blijft. Houdt iemand daardoor geen rol voor de instrumenten over, dan gaat het vinkje voor herinneringen uit; komt de rol terug, dan moet je het opnieuw aanzetten. Applicatiebeheerder komt nooit uit een groep.

### Geen applicatiebeheerder meer?

Verdwijnt de laatste applicatiebeheerder uit Socie, dan schakelt de ledensync dat account uit en meldt dat in het logboek. Open dan het beheer (`/_/`) op je eigen netwerk, zoek in de collectie `users` een actief lid op en geef het bij `manual_roles` de rol `applicatiebeheerder`.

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
