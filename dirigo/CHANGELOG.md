# Changelog

## 0.36.2

- De inlogcode heeft nu 6 cijfers in plaats van 8. Na een paar foute pogingen werkt een code niet meer; vraag dan een nieuwe aan.
- In de inlogmail staat ook de Engelse term "verification code". Zo herkent Gmail de code hopelijk en zet het er een knop bij om hem te kopiëren.
- Deze update past een instelling in de database aan. Maak eerst een back-up.

## 0.36.1

- De inlogmail heet nu "Je verificatiecode voor Dirigo" en de code staat direct bovenaan. Zo is de kans groter dat Gmail de code herkent en er een knop bij zet om hem te kopiëren.
- Opgelost: **Als app installeren** ontbrak in het gebruikersmenu voor wie al was ingelogd. Het punt staat er alleen in de browser, op een toestel waar Dirigo nog niet is geïnstalleerd.
- Had je Dirigo al als app op Android, dan kan het een paar dagen duren voor de snelkoppelingen er zijn: Chrome werkt een geïnstalleerde app bij als die dicht is, en de telefoon aan de lader en op wifi zit.

## 0.36.0

- Deze update past de database aan. Maak eerst een back-up.
- **Nieuw menu:** alles van jezelf staat bij elkaar onder **Mijn**. Op de computer klappen de onderdelen in en uit, op de telefoon blijft het submenu in beeld.
- **Instellingen** zijn per onderwerp gegroepeerd: Algemeen (voorheen Vereniging), Leden, Instrumenten en Bladmuziek. Rollen uit Socie staat bij Leden, Wat leden zien bij Bladmuziek.
- Op elk detail- en bewerkscherm zie je waar je bent, met een weg terug. Je filters in de lijst blijven staan.
- **Verwijderen** staat overal bovenaan. Op de telefoon zit het achter de knop met drie puntjes.
- **Dashboard:** wat actie vraagt staat vooraan. Met **Tegels kiezen** bepaal je per toestel wat je ziet.
- **Programma's** kunnen meer datums hebben. De dag na de laatste datum gaat een programma vanzelf naar Afgelopen; zonder datum doe je dat zelf. Let op: programma's die nu op Huidig staan met een datum in het verleden, gaan binnen een uur na de update naar Afgelopen. Met een nieuwe datum staan ze weer klaar.
- **Als app installeren** staat in het gebruikersmenu, als je browser dat kan. Op een iPhone of iPad zie je daar de stappen.
- Lang drukken op het app-icoon opent op Android direct Mijn muziek, Mijn instrumenten of Mijn meldingen; op een computer met de rechtermuisknop.
- Instrumentbeheerders zien op het app-icoon hoeveel meldingen er open staan, op een computer en, met berichten aan, op een iPhone of iPad. Android kent zo'n teller niet.
- Tabellen passen op de telefoon: je hoeft niet meer opzij te schuiven. Bij rapporten blijft de eerste kolom staan tijdens het schuiven.
- Opgelost: een partij met meer stemmen viel op de telefoon uit elkaar.

## 0.35.1

- Mijn muziek: heb je meer eigen partijen, dan staan die op de telefoon netjes onder elkaar, met het icoon voor Naar muziekapp rechts.
- De uitleg over Naar muziekapp toont nu het icoon van de knop.
- "Ophalen…" verdwijnt zodra het deelmenu opent, dus de knoppen verspringen dan niet meer.

## 0.35.0

- Leden krijgen een pushbericht zodra een programma op **Huidig** staat en er stukken in zitten: "Er staat nieuwe bladmuziek klaar". Een tik opent Mijn muziek. De naam van het programma staat er niet in.
- Later iets toegevoegd of gewijzigd? Met **Leden bericht sturen** bij het programma stuur je nog een bericht, hoogstens één keer per tien minuten.
- Leden die op geen enkel toestel berichten hebben aangezet, krijgen de volgende ochtend om 07:00 een mail met de programma's en een knop naar Mijn muziek. Hoogstens één per dag, en niet als er dan niets meer klaarstaat.
- Berichten zet een lid zelf aan, via de eigen naam → Berichten op dit toestel. Wie dat al had gedaan voor meldingen, krijgt nu ook berichten over bladmuziek. Zelf krijg je geen bericht over wat je zelf klaarzet.
- De geïnstalleerde app toont bij het openen een laadscherm met het logo van Dirigo en "a millway concept", tot het eerste scherm er is.
- Deze update past de database aan. Maak eerst een back-up. Over programma's die nu al op Huidig staan, gaat geen bericht uit.

## 0.34.0

- Nieuw bij Mijn muziek: **Naar muziekapp**. Daarmee zet je een partij in een bladmuziekapp op je telefoon of tablet, zoals MobileSheets of forScore. Het bestand krijgt een duidelijke naam, bijvoorbeeld `Finlandia - 2e cornet.pdf`.
- Bij een grote pdf vraagt Dirigo soms om nog een keer te tikken: het bestand staat dan klaar.
- De knop staat er alleen als je browser bestanden kan delen. Lukt dat niet, dan open je de partij zoals je gewend bent.

## 0.33.0

- De mails tonen nu bovenaan het logo en de naam van jullie orkest, en onderaan het logo van Dirigo. Zonder eigen logo staat bovenaan het Dirigo-icoon. Sommige mailprogramma's tonen afbeeldingen pas als je dat toestaat; de mail is dan nog steeds te lezen.
- Opgelost: wie op de beheerpagina van PocketBase inlogde vanaf een nieuw toestel, kreeg daarover een Engelse mail zonder opmaak. Die is nu in het Nederlands en in dezelfde opmaak.

## 0.32.0

- De stem van een opgeslagen partij kun je nu wijzigen: tik bij het stuk op het potlood. Verwijderen en opnieuw toevoegen hoeft niet meer.
- Bij het toevoegen van bestanden staan de partijen zonder herkende stem bovenaan, met een gekleurde rand. Onderaan staat waarom Opslaan nog niet kan, met een knop naar het eerste bestand zonder stem.
- Dirigo herkent meer slagwerk in bestandsnamen: Percussion, Vibraphone, Xylophone, Tubular Bells en Drum Kit. Dat werkt als je stemmen Percussie (of Slagwerk), Vibrafoon, Xylofoon, Buisklokken en Drum kit heten.
- Dirigo herkent nu ook één pdf voor meer stemmen, zoals `Solo Cornet 1,2,3`, `Percussion 1-3` en `Solo Cornet 4 & Repiano`. Staat er geen nummer bij, zoals `Percussion`, en heten je stemmen Percussie 1, 2 en 3, dan stelt Dirigo ze allemaal voor.
- Eén stem mag bij meer bestanden van een stuk horen. Dat kon al, maar de gele melding leek dat te verbieden; er staat nu dat je gewoon kunt opslaan.
- De stem van een lid stel je nu ook in bij Instellingen → Gebruikers, op de pagina van die persoon. Daarvoor heb je ook de rol Bladmuziekbeheerder nodig.
- Bij Instellingen → Secties klik je door naar de leden van een sectie.

## 0.31.0

- Nieuw voor leden: **Mijn muziek**. Daar staat het huidige programma, met de eigen partij bovenaan als knop. De andere partijen en de partituur staan er ingeklapt onder.
- Nieuw bij Bladmuziek: **Programma's**. Zet stukken op volgorde voor een concert of repetitieperiode. Een programma is concept, huidig of afgelopen; leden zien een concept nooit.
- De eigen partij volgt uit de sectie van een lid. Kies daarvoor één keer per stem de sectie, bij Instellingen → Stemmen. Speelt iemand een vaste stem, dan kies je die bij Instellingen → Stemmen per lid.
- Bij Instellingen → Vereniging kiest een applicatiebeheerder wat leden zien: alleen het huidige programma, alle programma's of het hele archief. Het begint op alleen het huidige programma.
- Alle instellingen staan nu bij elkaar in het menu onder **Instellingen**. Ook Instrumentsoorten, Instrumenttags en Stemmen vind je daar; de knoppen in de onderdelen zelf zijn weg. Je ziet alleen de instellingen die bij je rol horen.
- De link van een stuk kun je delen: een lid komt uit bij de eigen weergave van dat stuk, als het zichtbaar is.
- Een stuk dat in een programma staat en een stem die bij een lid is gekozen, kun je niet verwijderen.

## 0.30.3

- Een afgedrukt rapport heeft nu een kop met het logo en de naam van de vereniging. Rechtsboven staan Dirigo en de afdrukdatum. Zonder eigen logo staat er het Dirigo-icoon.

## 0.30.2

- Opgelost: bij een stuk met meer dan twintig pdf's werden de laatste bestanden geweigerd met "Too Many Requests". Dirigo wacht nu even en gaat dan vanzelf verder.
- Een extra stem bij een pdf haal je weer weg met het kruisje. De knop die de hele pdf uit de lijst haalt, heet nu "Bestand weghalen".
- Componist, arrangeur en uitgever krijgen suggesties uit wat je eerder hebt ingevuld.
- De stem Sopraancornet heet nu Es-cornet, en Slagwerk 3 is erbij gekomen. Had je de lijst al aangepast, dan blijven je eigen namen staan. Bestandsnamen als "Soprano Cornet" en "Eb Cornet" worden als Es-cornet herkend.
- Deze update past de database aan. Maak eerst een back-up. Heb je Dirigo nog openstaan, laad de app dan opnieuw.

## 0.30.1

- Bij Instellingen → Vereniging koppel je nu ook een Socie-groep aan de rol Bladmuziekbeheerder. Leden van de groep krijgen de rol, en verliezen die als ze de groep verlaten. Wie de rol met de hand heeft gekregen, houdt die.
- Deze update past de database aan. Maak eerst een back-up. Heb je Dirigo nog openstaan, laad de app dan opnieuw.

## 0.30.0

- Nieuw: Bladmuziek, een archief met al jullie stukken. Per stuk bewaar je de partituur en de partijen als pdf, en je zoekt op titel, componist, arrangeur of kastnummer. Accenten maken geen verschil: "dvorak" vindt ook Dvořák.
- Nieuwe rol: Bladmuziekbeheerder. Een applicatiebeheerder geeft die bij Instellingen → Gebruikers. De rol geeft geen inzage in instrumenten, leners of meldingen; het bestuur kan de bladmuziek inzien.
- Je voegt meer pdf's tegelijk toe (hoogstens 20 MB per bestand). Dirigo leest de stem uit de bestandsnaam, ook uit Engelse namen zoals "2nd Cornet"; bij twijfel kies je zelf.
- Een heel stuk toevoegen kan ook in één keer, met een zip of losse pdf's: kies bij Bladmuziek "Uit zip of pdf's". Dirigo stelt de titel voor en vult per bestand de stem in; jij controleert en slaat op.
- De lijst met stemmen begint met die van een brassband. Je past hem aan met de knop Stemmen.
- Leden zien hier nog niets van. Dat volgt in een latere versie.
- De pdf's gaan mee in de back-up. Die wordt dus groter en duurt langer, en de app staat tijdens de back-up stil. Kijk vóór het vullen hoeveel ruimte er vrij is.
- Foto's bij een melding openen nu ook als de telefoon tussendoor vergrendeld was.
- Deze update past de database aan. Maak eerst een back-up. Heb je Dirigo nog openstaan, laad de app dan opnieuw.

## 0.29.1

- Opgelost: bij uitlenen en bij onderhoud deed de knop Opslaan of Uitlenen niets meer als een datum was geweigerd en je daarna de andere datum verbeterde.

## 0.29.0

- Nieuw: Rapportages, in het menu onder Instrumenten, voor instrumentbeheerders en bestuur. Zestien vaste rapporten over bezit, uitlening, onderhoud en meldingen, waaronder een jaaroverzicht voor de vergadering.
- Elk rapport kun je afdrukken, en elke tabel exporteren als CSV.
- De inventarislijst per plek, Wie heeft wat en Afspraken bevatten namen van leners en zijn alleen voor intern gebruik. In de andere rapporten staan geen namen van leners.
- Wat onbekend is, telt niet als nul: bij totalen en gemiddelden staat hoeveel er ontbreekt. Het rapport Ontbrekende gegevens laat zien wat je nog kunt aanvullen.
- Nieuw: bij een afgevoerd instrument vul je een afvoerdatum en eventueel een reden in. Instrumenten die al waren afgevoerd, geef je zelf een afvoerdatum; tot dan staan ze bij Ontbrekende gegevens.
- Dirigo bewaart vanaf nu het verloop van waarde, staat, status en eigendom, en het moment waarop een melding wordt gesloten. Cijfers over de stand aan het eind van een jaar zijn er dus alleen vanaf deze versie, en van eerder gesloten meldingen is de doorlooptijd onbekend.
- Het dashboard en de dagelijkse mail rekenen nu met de Nederlandse datum. Vlak na middernacht telde nog de vorige dag.
- Deze update past de database aan. Maak eerst een back-up. Heb je Dirigo nog openstaan, laad de app dan opnieuw.

## 0.28.0

- Nieuw: berichten op je telefoon. Je zet ze per toestel aan in het gebruikersmenu (rechtsboven), bij "Berichten op dit toestel". Met "Proefbericht sturen" zie je of het werkt.
- Een instrumentbeheerder krijgt een bericht bij een nieuwe melding en bij een verzoek om een melding in te trekken. Een lid krijgt een bericht als een beheerder reageert op de melding of de status wijzigt. Over wat je zelf doet, krijg je niets.
- Op een iPhone of iPad werkt dit alleen als Dirigo op het beginscherm staat (iOS 16.4 of nieuwer). Open de app daar, log opnieuw in en zet de berichten aan.
- Een bericht kan ongeveer een minuut op zich laten wachten. Het is een extra: de dagelijkse mail en de schermen in de app blijven zoals ze zijn.
- Op het vergrendelscherm staan alleen een titel en het instrument (nummer en soort), nooit een naam, omschrijving, reactie of reden.
- Uitloggen zet de berichten op dat toestel uit. Ook als iemand anders inlogt, gaan ze uit.
- Voor berichten moet de server naar de pushdiensten van Google, Apple, Mozilla en Microsoft kunnen.
- Deze update past de database aan. Maak eerst een back-up. Heb je Dirigo nog openstaan, laad de app dan opnieuw.

## 0.27.1

- Veiliger: de app draait alleen nog eigen scripts en maakt alleen verbinding met de eigen server (Content-Security-Policy).
- Opgelost: na een update kon de app op een toestel nog een tijd op de oude versie blijven staan. Dit werkt vanaf de eerstvolgende update; bij deze update kan het nog één keer gebeuren.
- De documentatie beschrijft nu hoe je het beheer van PocketBase afschermt van internet. Controleer of je dat hebt ingesteld.

## 0.27.0

- Nieuw: de rollen Bestuur en Instrumentbeheerder kunnen uit een Socie-groep komen. Koppel de groep onder Instellingen → Vereniging. Leden van de groep krijgen de rol bij het opslaan; daarna werkt elke ledensync dit bij.
- Wie de groep verlaat, raakt de rol kwijt, tenzij die ook met de hand is gegeven.
- Houdt iemand zo geen rol voor de instrumenten over, dan gaat het vinkje voor herinneringen uit; komt de rol terug, dan moet je het opnieuw aanzetten.
- Bestaande rollen blijven met de hand gegeven rollen; niemand verliest iets. Wil je dat de groep het overneemt, haal dan na het koppelen het vinkje weg bij Gebruikers. Je eigen vinkje haalt een andere applicatiebeheerder weg.
- Applicatiebeheerder komt nooit uit een groep: die rol geef je per persoon.
- De API-key van Socie heeft hiervoor het recht Groups nodig.
- Nieuw: onder Instellingen → Vereniging stel je de naam van het orkest in en kun je een logo kiezen (PNG, JPEG of WebP, hoogstens 2 MB).
- De naam staat in het menu, op het inlogscherm, op de stickers en in de mails. Het logo staat in het menu en op het inlogscherm. Naam en logo zijn ook zonder inloggen te zien.
- Wijs je de eerste applicatiebeheerder aan in het PocketBase-beheer, of herstel je daar een rol, gebruik dan het veld `manual_roles` in plaats van `roles`.
- Deze update past de database aan. Maak eerst een back-up. Heb je Dirigo nog openstaan, laad de app dan opnieuw.

## 0.26.0

- Nieuw: onder Instellingen → Vereniging kies je het soort orkest: brassband, fanfare of harmonie.
- Bij Secties staat de knop "Secties voorstellen". Je vinkt aan welke secties van jullie soort orkest je wilt toevoegen; de rest blijft weg.
- Een ander soort orkest kiezen verandert alleen de voorstellen. Bestaande secties blijven zoals ze zijn.
- Een toegevoegde sectie deelt pas instrumenten als je er een Socie-groep aan koppelt, net als bij een sectie die je zelf maakt.
- Deze update past de database aan. Maak eerst een back-up.

## 0.25.0

- Nieuw: twee soorten beheerder. De applicatiebeheerder regelt gebruikers, rollen en secties; de instrumentbeheerder regelt instrumenten, leners, uitleningen, onderhoud en meldingen. Bestuur blijft alles van de instrumenten inzien.
- Rollen zijn te combineren: bij een gebruiker staan vinkjes in plaats van één keuze.
- Wie nu beheerder is, wordt allebei. Niemand hoeft opnieuw in te loggen.
- Gebruikers en Secties staan samen onder het nieuwe onderdeel Instellingen. Secties is dus verhuisd uit de instrumentenlijst.
- Wie alleen applicatiebeheerder is, ziet geen instrumenten, leners of meldingen, behalve de eigen. Geef iemand die dat wel nodig heeft ook de rol Bestuur of Instrumentbeheerder.
- Een instrumentbeheerder ziet van leden alleen naam en e-mailadres, om ze als lener te koppelen.
- De laatste applicatiebeheerder is in de app niet weg te halen. Wijs er het liefst twee aan; valt de laatste weg uit Socie, dan staat in DOCS hoe je iemand anders aanwijst.
- Deze update past de database aan. Maak eerst een back-up. Heb je Dirigo nog openstaan, laad de app dan opnieuw.

## 0.24.0

- Nieuw: secties die samen instrumenten gebruiken, zoals het slagwerk. Leden van een sectie zien die instrumenten bij Mijn instrumenten en kunnen er een probleem voor melden. Ook na het scannen van de sticker komen ze daar uit.
- Beheerders maken secties aan via de knop Secties in de instrumentenlijst en koppelen ze aan een groep in Socie. Bij het instrument kies je daarna wie het deelt. Wie in de sectie zit, regel je in Socie; een wijziging is binnen een uur zichtbaar.
- De API-key van Socie heeft hiervoor het recht Groups nodig. Zonder dat recht werkt de ledensync zoals voorheen, maar zijn er geen groepen om te kiezen.
- Meldt iemand een probleem die nog nooit iets leende, dan komt die persoon vanzelf in de lijst Leners te staan.
- Bij een lener met meldingen staat nu waarom verwijderen niet kan.
- Deze update past de database aan. Maak eerst een back-up.

## 0.23.0

- Nieuw: tags, losse labels op een instrument zoals "te koop". Beheerders houden de lijst bij via de knop Tags in de instrumentenlijst en vinken tags aan bij het instrument.
- Je filtert de instrumentenlijst op een tag, ook voor stickers en de export. De export heeft een kolom Tags.
- Per tag kies je of het uitleenformulier waarschuwt. Uitlenen kan dan nog steeds.
- Beheer en bestuur zien de tags, leden niet.
- Deze update past de database aan. Maak eerst een back-up.

## 0.22.0

- Nieuw: beheerders kunnen een lening bewerken: begindatum, verwachte terugbrengdatum, voorwaarden, borg en notities. Dat kan bij het instrument, op het tabblad Uitleen, ook als het instrument al terug is.
- Is bij een geïmporteerde lening de begindatum onbekend, dan vul je hem daar in. Daarna staat hij overal, ook bij het lid.

## 0.21.0

- Nieuw: een lid meldt zelf een probleem met een instrument dat het leent, met foto's. De knop staat bij Mijn instrumenten.
- Onder Mijn meldingen volgt het lid de status en leest het de reactie van de beheerder. Zolang de melding open is, kan het lid haar wijzigen of om intrekking vragen.
- Beheerders handelen meldingen af onder Instrumenten, bij Meldingen. Ze kunnen er meteen onderhoud bij vastleggen. Het bestuur leest mee.
- Open meldingen staan ook op het dashboard, bij het instrument en in de dagelijkse mail. Een nieuwe melding of een verzoek om intrekking is reden voor een mail; een melding die al in behandeling is niet.
- Een instrument of lener met meldingen kan niet worden verwijderd.
- Deze update past de database aan. Maak eerst een back-up.

## 0.20.0

Let op: na deze update kan elk actief lid uit Socie inloggen. Een lid ziet alleen de eigen geleende instrumenten.

Iedereen moet na deze update één keer opnieuw inloggen. Zorg dus dat het versturen van mail werkt.

- Nieuw: Mijn instrumenten laat zien welke instrumenten van de vereniging je in bruikleen hebt, met foto's en afspraken. Beheerders en bestuur vinden het onder Instrumenten.
- Een lid leest bij de eigen lening de voorwaarden en de borg. Kijk bij lopende leningen na of daar niets staat wat niet voor het lid bedoeld is. Aanpassen kan in de app nog niet, alleen in het beheer van PocketBase.
- Nieuw: een gebruikersmenu achter je naam (op de telefoon een rondje met je initialen), met Weergave, Uitloggen en het versienummer van de app op je toestel.
- Scan je als lid de sticker van een instrument dat je zelf leent, dan kom je op Mijn instrumenten. Bij een ander instrument lees je dat het niet op jouw naam staat.
- In Gebruikers heet "Geen toegang" nu "Lid". De lijst begint met beheer en bestuur; kies "Alle leden" om iemand een rol te geven.
- De app openen zonder verbinding logt je niet meer uit.
- De ledensync zet een account niet meer over op iemand anders met hetzelfde e-mailadres.
- Deze update past de database aan. Maak eerst een back-up.

## 0.19.0

- Nieuw: de mails van Dirigo zijn vernieuwd. Het dagelijkse overzicht linkt naar elk instrument, en de mail over een nieuw toestel is nu in het Nederlands.
- De teksten van de inlogmail en de mail over een nieuw toestel pas je niet meer aan in het beheer van PocketBase.

## 0.18.1

- Bij geïmporteerde leningen staat nu ook op de pagina's van het instrument en de lener, en bij het terugnemen, dat de begindatum onbekend is. Daar stond nog de datum van de import.

## 0.18.0

- Nieuw: Uitleningen laat zien wat er nu is uitgeleend, aan wie en wanneer het terug moet. De leners staan op het tweede tabblad.
- Het menu is ingedeeld in onderdelen. Overzicht en Uitleningen staan onder Instrumenten.
- "Waarde" heet nu "Huidige waarde", ook in de export.

## 0.17.0

- Nieuw: de inlogmail heeft naast de code een knop om direct in te loggen. Gebruik je Dirigo als app op je telefoon, vul dan de code in: de knop opent de browser.
- De knop gebruikt de Application URL uit de instellingen van PocketBase. Controleer of daar het publieke adres staat.
- Deze update past de database aan. Maak eerst een back-up.

## 0.16.0

- Nieuw: donkere weergave. De app volgt je toestel; met de knop Weergave kies je zelf licht of donker.

## 0.15.0

- Nieuw: de waarde van een instrument, bijvoorbeeld voor de verzekering. Bedragen die na de import in de notities stonden ("Waarde volgens lijst"), staan nu in dit veld.
- De export heeft een kolom Waarde en zet notities op één regel.
- Deze update past de database aan. Maak eerst een back-up.

## 0.14.0

- Nieuw: de instrumentenlijst exporteren als CSV-bestand voor Excel. Wat je filtert, komt in het bestand. Ook voor het bestuur.

## 0.13.2

- Extra beveiliging: de app kan in Home Assistant alleen nog bij de bestanden die hij nodig heeft (AppArmor).

## 0.13.1

- Dirigo komt voortaan uit de winkel van Millway.

## 0.13.0

- De app heet nu Dirigo. In Home Assistant is het een nieuwe app met een eigen, lege database: stop Bandmin voordat je Dirigo start, want ze gebruiken dezelfde poort.

## 0.12.0

- De app heet nu overal Bandmin en heeft een eigen logo, ook op het beginscherm van je telefoon.
- De herinneringsmail begint voortaan met "Bandmin" in het onderwerp.

## 0.11.0

- Updates komen voortaan vanzelf binnen in Home Assistant.

## 0.10.0

- Bij onderhoud zet je het instrument met een vinkje meteen op "in onderhoud" of weer op "beschikbaar".

## 0.9.0

- Brede stickers met merk, model en serienummer.

## 0.8.0

- Inventarisnummers volgen nu uit de soort instrument, en soorten beheer je zelf.

## 0.7.0

- QR-stickers voor instrumenten afdrukken op A4-stickervellen.

## 0.6.0

- Instrumenten filteren op status, staat, soort en lener.

## 0.5.0

- Gebruikers beheren in de app: rol, herinneringsmail, toegang en wanneer iemand laatst actief was.

## 0.4.1

- Technisch onderhoud.

## 0.4.0

- Nieuwe stijl, met een zijmenu op grotere schermen.

## 0.3.0

- Dashboard met te late uitleningen, gepland onderhoud en instrumenten in slechte staat.

## 0.2.7

- Technisch onderhoud aan de ontwikkelhulpmiddelen.

## 0.2.6

- Technisch onderhoud.

## 0.2.5

- Technisch onderhoud.

## 0.2.4

- Nieuwe versie van de onderliggende database-server.

## 0.2.3

- Technisch onderhoud.

## 0.2.2

- Technisch onderhoud: meer automatische tests.

## 0.2.1

- Nieuwe kleuren in de app.

## 0.2.0

- Vernieuwde schermen die prettiger werken op de telefoon.

## 0.1.0

- Eerste versie: instrumenten, leners, uitleningen en onderhoud bijhouden.
