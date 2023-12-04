Voor deze deeltaak moeten we op basis van onze gekozen techstack onderzoek doen. We leren hoe je systematisch onderzoek doet naar een passende tech-stack voor een opdracht én hoe je deze keuze kunt onderbouwen en presenteren. Het onderzoek is gebaseerd op: 
1. User experience (UX)
2. Developer experience (DX)
3. Content management experience (CX)

De techstack waar ik voor gekozen heb is:

Framework: Angular.<br>
Headless CMS: Strapi.

Angular bestaat sinds 2009 en veel bronnen zeggen dat het is ontwikkeld voor de optimale UX. Sinds het bestaan heeft Angular grote ontwikkelingen gemaakt in hun software. Hiervan vind je een timeline:<br>

<img width="793" alt="image" src="https://github.com/joelle78/choices-choices-the-tech-stack/assets/96306220/f099ba41-533e-48be-a208-ba97823ec584"><br>
Bron: https://www.monocubed.com/blog/websites-built-with-angular/

De afbeelding loopt tot het jaar 2018. Benieuwd naar de volledige roadmap? Dit kun je lezen met de volgende [link](https://angular.io/guide/roadmap).

## 1. User experience
De gebruikers van de website zijn: de opdrachtgever Mariska, medewerkers van Buurtcampus Oost en alle inwoners van Amsterdam Oost. De inwoners van Buurtcampus Oost zullen verschillen tussen jong volwassen en oud. Dit kunnen ook mensen zijn met een beperking. Daarom moet er ook genoeg rekening worden gehouden met toegankelijkheid. Ook zijn er bezoekers van PlantSwap die laagletterig zijn. Het doel van PlantSwap is meer jongere bezoekers te trekken en inwoners van Buurtcampus Oost samen te laten komen. De meeste gebruikers zullen de website bezoeken via hun smartphone. Er moet rekening worden gehouden met het feit dat niet iedereen beschikt over de nieuwste apparaten waarmee de website wordt bezocht en is het belangrijk dat er altijd een internet verbinding is wanneer er naar de website wordt gezocht. 

Een van de redenen waarom ik voor Angular heb gekozen is omdat Angular maakt gebruik van een Ahead of Time (AoT) compilatieproces, wat betekent dat de code van een applicatie wordt gecompileerd voordat deze wordt uitgevoerd in de browser. Dit vermindert de laadtijden van een applicatie, verbetert de prestaties en zorgt voor een betere gebruikerservaring. Er bestaan twee soorten compilers: de AoT en de JIT. De verschillen tussen beide zijn als volgt: 

<img width="840" alt="image" src="https://github.com/joelle78/choices-choices-the-tech-stack/assets/96306220/2fdd2355-e46d-4fe7-b4e0-e20607affcbf"><br>
Bron: https://www.geeksforgeeks.org/what-is-aot-and-jit-compiler-in-angular/

Ook beschikt Angular over Cross-browser Compatibiliteit. Dit houdt in dat Angular zorgt voor consistente prestaties voor verschillende webbrowsers. Dit minimaliseert de kans op compatibiliteitsproblemen en zorgt ervoor dat gebruikers de applicatie op een verschillende browsers kunnen gebruiken. De browser versies die Angular support zijn:<br>

<img width="835" alt="image" src="https://github.com/joelle78/choices-choices-the-tech-stack/assets/96306220/9fddf610-6434-4df8-8b5b-ccf2a6f6abb3"><br>
Bron: https://angular.io/guide/browser-support

Oorspronkelijk stond Angular bekend om mogelijke uitdagingen op het gebied van SEO (Search Engine Optimization) vanwege de manier waarop SPAs werken. Angular-applicaties laden echter vaak dynamische content in via JavaScript, wat kan resulteren in een vertraagde indexering of mogelijk het negeren van content door zoekmachines. Om dit probleem aan te pakken heeft het team van Angular verschillende functies en verbeteringen ingebracht. Bijvoorbeeld Angular Universal. Dit is een technologie waarmee ontwikkelaars server-side rendering (SSR) kunnen implementeren. Met SSR kunnen de HTML-pagina's op de server worden gegenereerd en naar de browser worden verzonden, waardoor zoekmachines gemakkelijker de inhoud kunnen indexeren.

## 2. Developer experience

## Angular:<br>
Angular is een populair front-end framework ontwikkeld door Google. Het is een open-source framework wat betekent dat de broncode voor iedereen vrij te gebruiken is. Angular wordt onder andere gebruikt om mobiele- en webapplicaties te ontwikkelen. Een van de redenen waarom ik voor Angular heb gekozen is omdat zij een grote gemeenschap hebben van ontwikkelaars. Hierdoor hebben ze een uitgebreide documentatie, tutorials. Hierdoor kan ik als ik vastloop veel vinden op het internet. Zo heeft Angular onder andere een [Discord](https://discord.com/invite/angular) server. En vele andere [communities](https://angular.io/resources?category=community) op verschillende platformen.

Ook kan er via Angular makkelijk componenten worden aangemaakt die op de gehele website hergebruikt kunnen worden. Dit bespaart veel tijd en werk veel overzichtelijker. In de terminal moet je de volgende command uitvoeren om een component aan te maken:

```ng generate component <component-name> ```

Daarnaast is Angular ook geschikt voor kleine en grote toepassingen. Dit is voordelig voor PlantSwap omdat de opdrachtgever er over na zit te denken om PlantSwap uit te breiden naar andere OBA's. 10 populaire websites die gebouwd zijn met Angular zijn:
- G-mail
- Forbes
- Upwork
- Paypal
- Jetblue
- Youtube
- Standard bank
- Wikiwand
- sho.com
- Sky for business

Angular hanteert een aantal web standaarden en best practices:
- HTML 5 en CSS3

- Typescript:
  TypeScript is een programmeertaal die is ontwikkeld door Microsoft. TypeScript voegt aan JavaScript extra functies toe, met name statische 
  typering.

- Webcomponents:
  Webcomponenten zijn een set webplatform-API's waarmee ontwikkelaars herbruikbare en op zichzelf staande componenten kunnen maken die kunnen 
  worden gebruikt in webapplicaties, ongeacht het JavaScript-framework dat wordt gebruikt.

- HTTP/rest:
   Angular-applicaties maken vaak gebruik van HTTP om gegevens op te halen van servers. Angular volgt de RESTful-architectuurprincipes bij het 
   communiceren met serverbronnen.

- A11y (Accessibility):
   Angular streeft naar toegankelijkheid door het ondersteunen van ARIA (Accessible Rich Internet Applications) en het leveren van tools en 
   richtlijnen om ervoor te zorgen dat Angular-applicaties bruikbaar zijn voor mensen met verschillende beperkingen.

- ECMAScript:
  Angular volgt de ECMAScript-standaard (de standaard waarop JavaScript is gebaseerd) en maakt gebruik van de nieuwste functies en syntaxis 
  die beschikbaar zijn in de ECMAScript-specificaties.

- Angular CLI:
  een krachtige tool die ontwikkelaars helpt bij het automatiseren van veelvoorkomende taken die verband houden met het ontwikkelen, bouwen en 
  implementeren van Angular-applicaties. Hieronder zijn er paar functies weergegeven die behoren tot Angular CLI 

<img width="405" alt="image" src="https://github.com/joelle78/choices-choices-the-tech-stack/assets/96306220/ac451642-4c5b-4636-884f-b20ffa6e8b71"><br>

Wat nadelig kan zijn van Angular en ik zelf ook een beetje ervaarde is dat Angular een steile leercurve heeft. Vooral voor nieuwe ontwikkelaars. Het framework introduceert veel concepten zoals modules, services, dependency injection en TypeScript. Om hier vertrouwd te raken met de verschillende concepten is het bouwen van kleine projecten en de documentatie en bronnen van de Angular-gemeenschap te volgen een goede oplossing.

## Strapi:<br>
Strapi is een open-source headless contentmanagementsysteem (CMS) waarmee ontwikkelaars flexibele API's kunnen bouwen en beheren voor websites en applicaties. Het stelt gebruikers in staat om content te creëren, te organiseren en te publiceren via een gemakkelijke interface en biedt veel aanpasbare mogelijkheden voor het beheren van digitale inhoud. Hierbij kan je denken aan teksten, afbeeldingen en andere gegevens.

Naar onderzoek te hebben gedaan naar Strapi was een van de voordelen dat content eenvoudig opgehaald kon worden en aangepast uit de API. Het aanpassen ervaarde ik inderdaad als gemakkelijk. Alleen de content ophalen ging bij mij iets lastiger. Text fields heb ik wel kunnen renderen uit mijn API alleen lukte dit niet met de images van de stekjes. Strapi heeft ook een grote community dus er is veel over te vinden op het internet zoals tutorials en documentaties. Dit heeft mij tot het heden nog niet geholpen om dit probleem op te lossen. Een ander voordeel van Strapi is dat je aangepaste contenttypes kan maker. Dit kon ik dan makkelijk toepassen op mijn eigen project. Ook is Strapi geschikt voor kleine en grote projecten, net zoals Angular. Dus dit is ook voordelig voor PlantSwap als zij nog verder willen uitbreiden.

Er zijn veel projecten gerealiseerd met Strapi. Zo hebben zij besloten een [showcase](https://strapi.io/showcases) pagina te maken. Hier kan iedereen zijn website uploaden die gerealiseerd is met Strapi. Je kan filteren op technologies en use cases.

## 3. Content management experience
Voor de opdrachtgever PlantSwap moet een CMS omgeving makkelijk aanpasbaar zijn. Ze hebben namelijk niet altijd een stagiair die dit kan onderhouden. Dus voor iemand van Buurtcampus Oost moet het ook te begrijpen zijn. Strapi is een makkelijke omgeving als de gehele website structuur al staat, en er alleen maar content gewijzigd hoeft te worden en niet toegevoegd. Dus voor het toevoegen van content zal de opdrachtgever de developer wel altijd nog nodig hebben. Wat ook fijn is aan Strapi is dat ze een grote Community hebben en ondersteuning. Zo beschikken zij ook over een [Discord](https://discord.com/invite/strapi) server en ook over een [Youtube Channel ](https://www.youtube.com/@Strapi) met vele tutorials. Strapi heeft een groeiende gemeenschap van gebruikers en ontwikkelaars die beschikbaar zijn voor ondersteuning en het delen van best practices. Daarnaast vind ik persoonlijk dat Strapi er overzichtelijk uit ziet. Een voorbeeld van het dashboard is: 

<img width="900" alt="image" src="https://github.com/joelle78/choices-choices-the-tech-stack/assets/96306220/1992a64d-ec66-45fc-928c-b3160dc7b8d6">

## 4. Bronnen:
- https://idas.nl/Technologie/Angular 
- https://seclgroup.com/10-best-examples-of-websites-and-apps-built-with-angular/#10-popular-websites-made-with-angular
- https://docs.strapi.io/dev-docs/integrations/angular
- https://angular.io/docs

