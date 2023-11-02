Voor deze deeltaak moeten we op basis van onze gekozen techstack onderzoek doen. We leren hoe je systematisch onderzoek doet naar een passende tech-stack voor een opdracht én hoe je deze keuze kunt onderbouwen en presenteren. Het onderzoek is gebaseerd op: 
1. User experience (UX)
2. Developer experience (DX)
3. Content management experience (CX)

## 1. User experience
De gebruikers van mijn website zijn: de opdrachtgever Mariska, medewerkers van Buurtcampus Oost en alle inwoners van Buurtcampus Oost. De inwoners van Buurtcampus Oost zullen verschillen tussen jong volwassen en oud. Dit kunnen ook mensen zijn met een beperking. Het doel van PlantSwap is meer jongere bezoekers te trekken en inwoners van Buurtcampus Oost samen te laten komen. De meeste gebruikers zullen de website bezoeken via hun smartphone. 

Lighthouse test:<br>
<img width="514" alt="image" src="https://github.com/joelle78/choices-choices-the-tech-stack/assets/96306220/9aa93075-49a0-4d8e-9be7-df6815cc141c">
<img width="832" alt="image" src="https://github.com/joelle78/choices-choices-the-tech-stack/assets/96306220/74b7d804-2c02-4419-981e-1d580ef3f480">

## 2. Developer experience
De techstack waar ik voor gekozen heb is:

Framework: Angular.<br>
Headless CMS: Strapi.

Angular:<br>
Angular is een populair open-source webapplicatieframework dat voornamelijk wordt onderhouden door Google en een gemeenschap van individuele ontwikkelaars en bedrijven. Het wordt vaak gebruikt voor het bouwen van dynamische, single-page webtoepassingen en is geschreven in TypeScript. Angular is ontworpen om het gemakkelijker te maken om complexe webtoepassingen te ontwikkelen door een gestructureerd raamwerk te bieden voor het maken van modulaire en onderhoudsvriendelijke code.

Wat Angular aantrekkelijk maakt voor developer is:
- Structuur en modulariteit: Angular bevordert de ontwikkeling van goed gestructureerde en modulaire code. Het maakt gebruik van componenten en modules om de codebase te organiseren, wat de herbruikbaarheid en onderhoudbaarheid van de code verbetert.

- TypeScript: Angular is geschreven in TypeScript, een superset van JavaScript die statische typen ondersteunt. Dit helpt ontwikkelaars bij het detecteren van fouten tijdens het ontwikkelproces en het verbetert de leesbaarheid en onderhoudbaarheid van de code.

- Sterke gemeenschapsondersteuning: Angular heeft een actieve gemeenschap van ontwikkelaars en biedt uitgebreide documentatie, tutorials en hulpmiddelen. Dit maakt het gemakkelijker voor ontwikkelaars om problemen op te lossen en kennis op te doen.

- Krachtige databinding: Angular biedt tweerichtingsdatabinding, wat betekent dat wijzigingen in de gebruikersinterface automatisch worden gesynchroniseerd met de gegevens en vice versa. Dit vereenvoudigt het beheer van gegevens en interactie met de gebruikersinterface.

- Herbruikbaarheid: Met Angular kunnen ontwikkelaars aangepaste componenten en modules maken die gemakkelijk kunnen worden hergebruikt in verschillende delen van een toepassing of in verschillende toepassingen. Dit bespaart tijd en moeite.

- Cross-platform ontwikkeling: Met Angular kunnen ontwikkelaars webtoepassingen ontwikkelen die op verschillende platforms kunnen draaien, waaronder desktop, mobiel en het web.

- Krachtige tools: Angular wordt geleverd met een reeks krachtige tools, zoals de Angular CLI, die ontwikkelaars helpen bij het genereren van code, het uitvoeren van tests en het optimaliseren van toepassingen voor productie.

- Beveiliging: Angular heeft ingebouwde beveiligingsfuncties, zoals Cross-Site Scripting (XSS) en Cross-Site Request Forgery (CSRF) bescherming, die ontwikkelaars helpen bij het bouwen van veilige toepassingen.

- Schaalbaarheid: Angular is geschikt voor het ontwikkelen van zowel kleine als grote toepassingen. Het biedt tools en best practices voor schaalbare ontwikkeling.

- Ondersteuning voor Progressive Web Apps (PWAs): Angular ondersteunt de ontwikkeling van Progressive Web Apps, waarmee webtoepassingen kunnen worden geïnstalleerd en offline kunnen worden gebruikt.

Strapi:<br>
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
Voor de opdrachtgever PlantSwap moet een CMS omgeving makkelijk aanpasbaar zijn. Ze hebben namelijk niet altijd een stagiair die dit kan onderhouden. Dus voor iemand van Buurtcampus Oost moet het ook te begrijpen zijn. Strapi is een makkelijke omgeving als de gehele website structuur al staat, en er alleen maar content gewijzigd hoeft te worden en niet toegevoegd. Dus voor het toevoegen van content zal de opdrachtgever de developer wel altijd nog nodig hebben. Wat ook fijn is aan Strapi is dat ze een grote Community hebben en ondersteuning. Strapi heeft een groeiende gemeenschap van gebruikers en ontwikkelaars die beschikbaar zijn voor ondersteuning en het delen van best practices.

