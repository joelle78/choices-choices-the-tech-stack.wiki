Voor deze deeltaak moeten we op basis van onze gekozen techstack onderzoek doen. We leren hoe je systematisch onderzoek doet naar een passende tech-stack voor een opdracht én hoe je deze keuze kunt onderbouwen en presenteren. Het onderzoek is gebaseerd op: 
1. User experience (UX)
2. Developer experience (DX)
3. Content management experience (CX)

De techstack waar ik voor gekozen heb is:

Framework: Angular.<br>
Headless CMS: Strapi.

## 1. User experience
De gebruikers van de website zijn: de opdrachtgever Mariska, medewerkers van Buurtcampus Oost en alle inwoners van Buurtcampus Oost. De inwoners van Buurtcampus Oost zullen verschillen tussen jong volwassen en oud. Dit kunnen ook mensen zijn met een beperking. Daarom moet er ook genoeg rekening worden gehouden met toegankelijkheid. Het doel van PlantSwap is meer jongere bezoekers te trekken en inwoners van Buurtcampus Oost samen te laten komen. De meeste gebruikers zullen de website bezoeken via hun smartphone. Er moet rekening worden gehouden met het feit dat niet iedereen beschikt over de nieuwste apparaten waarmee de website wordt bezocht en is het belangrijk dat er altijd een internet verbinding is wanneer er naar de website wordt gezocht. 

Een van de redenen waarom ik voor Angular heb gekozen is omdat Angular maakt gebruik van een Ahead of Time (AoT) compilatieproces, wat betekent dat de code van een applicatie wordt gecompileerd voordat deze wordt uitgevoerd in de browser. Dit vermindert de laadtijden van een applicatie, verbetert de prestaties en zorgt voor een betere gebruikerservaring.


## 2. Developer experience

## Angular:<br>
Angular is een populair front-end framework ontwikkeld door Google. Het is een open-source framework wat betekent dat de broncode voor iedereen vrij te gebruiken is. Angular wordt onder andere gebruikt om mobiele- en webapplicaties te ontwikkelen. Een van de redenen waarom ik voor Angular heb gekozen is omdat zij een grote gemeenschap hebben van ontwikkelaars. Hierdoor hebben ze een uitgebreide documentatie, tutorials. Hierdoor kan ik als ik vastloop veel vinden op het internet. 

Ook kan er via Angular makkelijk componenten worden aangemaakt die op de gehele website hergebruikt kunnen worden. Dit bespaart veel tijd en werk veel overzichtelijker. In de terminal moet je de volgende command uitvoeren om een component aan te maken:

```ng generate component <component-name> ```

Daarnaast is Angular ook geschikt voor kleine en grote toepassingen. Dit is voordelig voor PlantSwap omdat de opdrachtgever er over na zit te denken om PlantSwap uit te breiden naar andere OBA's.

## Strapi:<br>
Strapi is een "headless" content management systeem (CMS) in de vorm van een softwaretoepassing. Met Strapi kunnen gebruikers content beheren, zoals tekst, afbeeldingen en andere gegevens, zonder dat ze zich zorgen hoeven te maken over hoe die content wordt weergegeven op een website of app. Het "headless" aspect betekent dat Strapi zich niet bezighoudt met de presentatie van de content, wat flexibiliteit biedt voor ontwikkelaars om de content op verschillende manieren weer te geven, zoals op websites, mobiele apps of andere platforms.

Wat Strapi aantrekkelijk maakt voor een ontwikkelaar is:
- Flexibiliteit en aanpasbaarheid: Strapi biedt ontwikkelaars de vrijheid om aangepaste contenttypes te maken en te beheren. Hierdoor kunnen ontwikkelaars contentstructuren definiëren die perfect passen bij de behoeften van hun projecten, in plaats van te werken met vooraf gedefinieerde structuren.

- Headless architectuur: Strapi is een headless CMS, wat betekent dat het de frontend en backend van een applicatie scheidt. Dit maakt het gemakkelijk om content te leveren via verschillende kanalen, zoals websites, mobiele apps en andere platforms, en stelt ontwikkelaars in staat om de frontend-technologie van hun keuze te gebruiken.

- API-first benadering: Strapi is opgebouwd rond een API-first benadering, wat betekent dat content beschikbaar is via RESTful API's en GraphQL. Hierdoor kunnen ontwikkelaars de content eenvoudig ophalen en aanpassen, en integreren met verschillende technologieën en apparaten.

- Eenvoudige installatie en configuratie: Strapi kan snel worden geïnstalleerd en geconfigureerd, en het wordt geleverd met een intuïtieve gebruikersinterface waarmee ontwikkelaars contenttypes, velden en relaties kunnen beheren zonder veel programmeerwerk.

- Community en plugins: Strapi heeft een actieve community die bijdraagt aan de ontwikkeling van plugins en extensies. Hierdoor kunnen ontwikkelaars functionaliteit toevoegen aan hun projecten zonder helemaal opnieuw te hoeven bouwen.

- Schaalbaarheid: Strapi is schaalbaar en kan worden gebruikt voor kleine persoonlijke projecten, maar ook voor grootschalige bedrijfstoepassingen. Het is geschikt voor uiteenlopende projecten.

- Beveiliging: Strapi biedt beveiligingsfuncties, waaronder toegangscontrolelijsten (ACL's), gebruikersautorisatie en authenticatie, en de mogelijkheid om beveiligingsbeleid aan te passen aan specifieke projectbehoeften.

- Real-time updates: Strapi ondersteunt real-time updates via WebSockets, waardoor ontwikkelaars real-time functionaliteit kunnen toevoegen aan hun applicaties, zoals chat of live updates.

- Contentversies en herstel: Strapi biedt contentversies en herstelopties, waarmee ontwikkelaars eenvoudig eerdere versies van content kunnen herstellen en bijhouden wie wijzigingen heeft aangebracht.

## 3. Content management experience
Voor de opdrachtgever PlantSwap moet een CMS omgeving makkelijk aanpasbaar zijn. Ze hebben namelijk niet altijd een stagiair die dit kan onderhouden. Dus voor iemand van Buurtcampus Oost moet het ook te begrijpen zijn. Strapi is een makkelijke omgeving als de gehele website structuur al staat, en er alleen maar content gewijzigd hoeft te worden en niet toegevoegd. Dus voor het toevoegen van content zal de opdrachtgever de developer wel altijd nog nodig hebben. Wat ook fijn is aan Strapi is dat ze een grote Community hebben en ondersteuning. Strapi heeft een groeiende gemeenschap van gebruikers en ontwikkelaars die beschikbaar zijn voor ondersteuning en het delen van best practices. Daarnaast vind ik persoonlijk dat Strapi er overzichterlijk uit ziet. 

