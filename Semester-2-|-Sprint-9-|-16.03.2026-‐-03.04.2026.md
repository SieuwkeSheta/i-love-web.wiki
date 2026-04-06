## Ma 16 ma
### Sprint planning en User Generated Content
- [Uitleg sprint planning](https://github.com/fdnd-task/the-web-is-for-everyone-interactive-functionality/blob/main/docs/sprint-planning.md#sprint-planning)
- [Uitleg User Generated Content](https://github.com/fdnd-task/the-web-is-for-everyone-interactive-functionality/blob/main/docs/user-generated-content.md#user-generated-content)

#### Begin Progressive Enhancement

> Progressive Enhancement is een coding strategie, waarmee je er voor kunt zorgen dat je website het _altijd_ doet, voor _iedereen_.

**3 Staps strategie:**
1. Bouw de functionaliteit robuust, met de simpelste techniek (HTML en Server-Side Rendering)​
2. Voeg Baseline CSS voor de huisstijl toe​
3. _Enhance_ de functionaliteit geleidelijk voor een betere User Experience​ (De leukste stap. Met moderne CSS en client-side JS.)

## Di 17 ma
### 14e CSS Challenge: Customizable selects
[14e CSS Challenge, Customizable selects, met oefeningen voor het leren en begrijpen van "Customizable selects" in CSS](https://github.com/fdnd-task/css-challenges/blob/main/docs/challenge_select.md)

<img width="500" alt="image" src="https://github.com/user-attachments/assets/842c1516-0be8-4f5e-ab89-fed190d224fa" />


> Bron: [Updates to the customizable select API - @Una Kravets](https://una.im/select-updates/)

Aantekeningen:

<img width="300" alt="image" src="https://github.com/user-attachments/assets/c81bde2a-b776-4147-95e4-93879bc0e1f0" />

<img width="300" alt="image" src="https://github.com/user-attachments/assets/49a4f346-a612-40a4-9f1d-0ee55b524ade" />

## Wo 18 ma
### UI states voor POST interacties
[Uitleg UI states voor POST interactie](https://github.com/fdnd-task/the-web-is-for-everyone-interactive-functionality/blob/main/docs/ui-states.md#ui-states-voor-post-interactie)

<img width="500" alt="image" src="https://github.com/user-attachments/assets/888f248e-9f96-4977-a4c9-202b70010a9f" />

>_"Verschillende states van dezelfde pagina."_
> <br> Bron: [How to fix a bad user interface - @Scott Hurff](https://www.scotthurff.com/posts/why-your-user-interface-is-awkward-youre-ignoring-the-ui-stack/)_

**Overzicht UI states:**
1. Loading State - als er iets aan het laden is
<br> <img width="200" alt="image" src="https://github.com/user-attachments/assets/5ec95644-122b-4f58-b5af-fcfee4130a74" />

2. Partial State - Een incomplete of een transititie naar volledige data
<br> <img width="200" alt="image" src="https://github.com/user-attachments/assets/9d82130c-ee18-4cc8-93fe-f93226d08f27" />

3. Error State - als er iets is fout gegaan
<br> <img width="200" alt="image" src="https://github.com/user-attachments/assets/6ca5663d-8682-4262-bc05-8509c17a7cde" />

4. Ideal state - hoe de pagina er uit moet komen te zien in de beste omstandigheden
<br> <img width="200" alt="image" src="https://github.com/user-attachments/assets/6272f9e3-75fc-4767-ac39-a446c3e7869a" />

5. Empty State - als er nog niets is gepost
<br> <img width="200" alt="image" src="https://github.com/user-attachments/assets/b139a666-77c1-4a32-9a12-df4a4ee559ba" />

6. Succes State - als een post is gelukt
<br> <img width="200" alt="image" src="https://github.com/user-attachments/assets/d44eab66-6344-4101-82a6-37f1dc9f0cf0" />

## Do 19 ma

## Vrij 20 ma
### Practicum GET & POST 
Aantekeningen:

<img width="300" alt="image" src="https://github.com/user-attachments/assets/fae13a20-c12e-46b4-9b9f-f41bbca6c632" />

***

## Ma 23 ma
### Progressive Enhancement
- [Uitleg over Progressive Enhancement](https://github.com/fdnd-task/progressive-enhancement/blob/main/docs/INSTRUCTIONS.md#progressive-enhancement)
- [Strategieën en voorbeelden voor verschillende enhancements](https://github.com/fdnd-task/progressive-enhancement/blob/main/docs/INSTRUCTIONS.md#strategie%C3%ABn-en-voorbeelden-voor-verschillende-enhancements)

#### Strategieën en voorbeelden voor verschillende enhancements

**De Cascade**
<br> Browsers negeren CSS values die ze niet kennen. [Zie voorbeeld](https://github.com/fdnd-task/progressive-enhancement/blob/main/docs/INSTRUCTIONS.md#de-cascade).

**Feature detection in CSS: @supports**
<br> Test of een browser een bepaalde feature ondersteunt, voordat je ook _gerelateerde_ properties verandert. [Zie voorbeeld](https://github.com/fdnd-task/progressive-enhancement/blob/main/docs/INSTRUCTIONS.md#feature-detection-in-css-supports).

**Media Queries in CSS: @media**
<br> Met media queries maak je een layout complexer, met bijvoorbeeld meerdere kolommen of animaties. [Zie voorbeeld](https://github.com/fdnd-task/progressive-enhancement/blob/main/docs/INSTRUCTIONS.md#media-queries-in-css-media).

**Feature detection in JS**
<br> In JavaScript kun je controleren of een bepaalde feature ondersteund wordt, voordat je deze gebruikt. Browsers die deze feature niet ondersteunen, zorgen dan niet voor een error. [Zie voorbeeld](https://github.com/fdnd-task/progressive-enhancement/blob/main/docs/INSTRUCTIONS.md#feature-detection-in-js).

**Verrijk UI met JS**
<br> Gebruik client-side JavaScript om een prima werkend formulier in HTML nét iets prettiger te maken. [Zie voorbeeld](https://github.com/fdnd-task/progressive-enhancement/blob/main/docs/INSTRUCTIONS.md#verrijk-ui-met-js).

**Verberg UI die JS vereist**
<br> Als je client-side JavaScript voor functionaliteit gebruikt, en je hebt daar bepaalde UI elementen voor nodig, verberg deze dan eerst in je HTML. Met JavaScript kun je ze tonen. Mocht er iets mis gaan (en dat gebeurt vaker dan je denkt of hoopt), dan heeft je bezoeker in ieder geval geen knoppen die niks doen. [Zie voorbeeld](https://github.com/fdnd-task/progressive-enhancement/blob/main/docs/INSTRUCTIONS.md#verberg-ui-die-js-vereist).

**Binnen HTML zelf Progressive Enhancement**
<br> Veel features in HTML zelf zijn al _progressively enhanced_. Browsers negeren HTML elementen die ze niet kennen. [Zie voorbeeld](https://github.com/fdnd-task/progressive-enhancement/blob/main/docs/INSTRUCTIONS.md#gebruik-binnen-html-zelf-progressive-enhancement).

**Polyfills**
<br> Veel features zijn (tijdelijk) met JavaScript na te maken. Dit worden _polyfills_ genoemd. [Zie voorbeeld](https://github.com/fdnd-task/progressive-enhancement/blob/main/docs/INSTRUCTIONS.md#polyfills).

**Verschil HTML, CSS, JS:**

- Als een HTML element niet wordt herkend door een browser zal standaard een `<span>` worden gerenderd, de content wordt getoond. Een onbekend HTML attibuut zal worden genegeeerd.

- Als een browser CSS niet ondersteunt zal dit worden genegeerd. (Daarom is de Cascade ook zo'n goede strategie om toe te passen als je moderne CSS technieken wil gebruiken)

- Als een browser JS niet ondersteunt of er zit een bug in de code, krijg je een error en stopt het script. Dit betekent dat code onder de error niet wordt uitgevoerd. (Als je dan de HTML goed hebt staan, valt de website automatisch terug naar de laag die het wel goed doet!)

## Di 24 ma

## Wo 25 ma
### Browsers en Feature detection
- [Uitleg over Browsers en feature detection](https://github.com/fdnd-task/the-web-is-for-everyone-interactive-functionality/blob/main/docs/browsers-en-feature-detection.md#browsers-en-feature-detection)
- [Polypane browser](https://polypane.app/)
- [BrowserStack for Github Students](https://www.browserstack.com/github-students)

<img width="300" alt="image" src="https://github.com/user-attachments/assets/bc7afbe3-f96c-4f64-a5a2-7757cc6339b7" />

Aantekeningen:

<img width="300" alt="image" src="https://github.com/user-attachments/assets/1a5150fc-81db-4f82-b5ab-c0a458d1f04e" />

#### Web Platform Baseline
Met de _Web Platform Baseline_ kan je bepalen hoe je technieken kan gebruiken voor je website. Check [caniuse.com](https://caniuse.com/?search=Nesting) wat de baseline van een element/ feature is.

Baseline bestaat uit 3 fases:

- **Limited Availability**
<br> Als een techniek nieuw is en nog niet door veel browser wordt ondersteund. Je kan de techniek als enhancement gebruiken voor je website. Het zou kunnen dat de techniek en hoe de browsers het implementeren nog gaat veranderen.

- **Newly Available**
<br> Een technische feature wordt ondersteund door de grote browsers Chrome, Edge, Safari and Firefox. Je kan de techniek als enhancement gebruiken voor je website.

- **Widely Available**
<br> Als een feature meer dan 30 maanden wordt ondersteund door de grote browsers kan je de techniek veilig gebruiken.

## Do 26 ma 

## Vrij 27 ma
### We ❤️ Web - Bram Duvigneau - Toegankelijkheid (blind)
> "Code was nooit het moeilijkste deel van je vak"

- Een LLM is getraind op wat er al was, jij bent getraind op wat je hebt meegemaakt
- Waymo zelfrijdende auto's zijn handig voor blinde mensen, zeker als je een blinde geleide hond hebt
- Meta Glasses worden door veel blinden gebruikt
- Robot honden zijn handig, maar ze missen het instinct van een echte hond bijvoorbeeld het herkennen van de omgeving en daar op reageren

*** 

## Ma 30 ma
### User Preferences
[Uitleg over User preferences](https://github.com/fdnd-task/the-web-is-for-everyone-interactive-functionality/blob/main/docs/user-preferences.md#user-preferences)

> "Een _media query_ ‘luistert’ naar de instellingen van de gebruiker. Zo kan je een andere layout of kleurenschema laten zien als gebruikers dit hebben ingesteld."

[Media Queries Level 5](https://www.w3.org/TR/mediaqueries-5/#media)

In de level 5 user preference media features kan je in CSS rekening houden met verschillende gebruikersinstellingen, zoals:

- prefers-reduced-motion
- prefers-reduced-transparency
- prefers-contrast
- forced-colors
- prefers-color-scheme
- prefers-reduced-data
- inverted-colors (color media features)




## Di 31 ma

## Wo 01 apr

## Do 02 Apr
### Retrospect sprint 9
#### Vragenlijst / Zelftest
0pnt = 🫣 | Ik ben hier nog niet aan toe gekomen

1pnt = 😅 | Ik heb hiermee geëxperimenteerd, maar ik weet nog niet goed wat dit is

2pnt = 🤓 | Ik begrijp dit, maar ik kan het nog niet (helemaal) zelfstandig toepassen

3pnt = 🥞 | I got this

1) Ik kan uitleggen wat NodeJS, Express en Liquid zijn, hoe die samenwerken, en hoe ik daarmee lokaal een server kan maken. 🤓

2) Ik weet wat het doel van package.json is, heb met npm packages geïnstalleerd en weet hoe ik die gebruik in mijn server code. 😅

3) Ik kan met commando’s in de terminal een NodeJS project starten en stoppen, en kan uitleggen wanneer herstarten nodig is. 🥞
<br> - `npm start` om te starten, `CTRL + C` om te stoppen. Herstart is nodig wanneer er wijzigingen zijn in de server.js. 

4) Ik heb een strategie voor debuggen in NodeJS, en weet hoe ik console.log() in kan zetten en uit kan lezen op de server. 🥞
<br> - Bijv: `console.log(MultipleGroupslistapiResponseJSON)` in een `GET` route. Ga naar die live pagina en lees de terminal uit in VSCodium.

5) Ik weet wat URLs zijn, en kan de verschillende onderdelen van een URL benoemen en gebruiken. 🤓
<br> - [Parts of an URL - @web.dev](https://web.dev/articles/url-parts)

6) Ik weet wat in Express routes en route parameters zijn, en ik kan zelf een nieuwe route aanmaken volgens mijn eigen URL ontwerp. 🥞
<br> - [Perma link of my GET route /groups/:slug](https://github.com/SieuwkeSheta/the-web-is-for-everyone-interactive-functionality/blob/5aec946f6ddd5e0f4b94745c5b53ee84b5b5c387/server.js#L51-L58)

7) Ik weet wat de request en response argumenten zijn binnen een route callback functie in Express, en welke ik waarvoor kan gebruiken. 😅

8) Ik weet wat een query parameter is, hoe ik die kan gebruiken in server-side code, en hoe ik die via links en formulieren kan veranderen. 🤓

9) Ik snap wat HTTP is, kan het verschil tussen GET en POST methods uitleggen, en snap dat mijn NodeJS code zowel server als client is. 🤓

10) Ik weet wat een REST API is, wat valide JSON data is en kan JSON data fetchen van verschillende API endpoints. 🤓
<br> - [Perma link snappmaps endpoint][https://github.com/SieuwkeSheta/the-web-is-for-everyone-interactive-functionality/blob/5aec946f6ddd5e0f4b94745c5b53ee84b5b5c387/server.js#L63]

11) Ik kan data uit een REST API filteren, sorteren of doorzoeken door query parameters aan te passen. 🥞

12) Ik kan uitleggen wat Liquid doet, wat een view is, wat server-side rendering inhoudt en hoe ik data aan een view meegeef om dynamische HTML te renderen. 🤓

13) Ik weet hoe ik in Liquid partials kan maken en gebruiken, en data mee kan geven aan partials. 🤓

14) Ik weet hoe ik verschillende Liquid filters toe kan passen en waar ik kan vinden hoe ze werken. 🥞

15) Ik heb een strategie voor het debuggen van dynamische data in Liquid views met het json filter. 🥞

16) Ik weet wat control flow in Liquid is, en hoe ik if en for loops kan gebruiken in een Liquid view. 😅

17) Ik weet wat variabelen, objects, functions, keywords, arrays, strings, statements en expressions zijn in JavaScript. 😅

18) Ik snap wat de async en await keywords doen in JavaScript code, en wat die te maken hebben met promises. 😅

19) Ik begrijp het verschil tussen client-side JS en server-side JS en kan uitleggen waarom JS in browsers onbetrouwbaarder is dan NodeJS. 😅

20) Ik kan gebruikers via een formulier data met een POST naar mijn server laten sturen, dit bewaren in een variabele en gebruiken in views. 😅

21) Ik kan naar de server gePOSTe formulier data bewaren in een REST API en weet die weer terug te vinden via een filter. 😅

22) Ik weet hoe ik Content First en mock data in kan zetten om snel een HTML prototype te maken met server-side code. 😅

23) Ik weet hoe ik verschillende UI states uit de UI stack kan verwerken in mijn views, en hoe ik daarin feedforward en feedback mix. 😅

24) Ik weet dat ik niet weet hoeveel verschillende devices, operating systems, browsers, versies en varianten daarvan er in gebruik zijn en wat dat betekent voor testen. 🥞

25) Ik weet wat Progressive Enhancement betekent, en ken minimaal vijf strategieën om dat toe te passen in mijn HTML, CSS en JS, waaronder feature detection. 😅

Totaal aantal puntent: 46

## 🐣 Vrij 03 apr 🐣