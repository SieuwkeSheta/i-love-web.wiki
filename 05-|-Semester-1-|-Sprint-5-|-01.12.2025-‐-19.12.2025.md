## Ma 1 dec
### Sprint planning

[Sprint planning](https://github.com/fdnd-task/fix-the-flow-interactive-website/blob/main/docs/sprint-planning.md)

### User Interface Design
[Uitleg over User Interface Design](https://github.com/fdnd-task/fix-the-flow-interactive-website/blob/main/docs/user-interface-design.md)

**Feedforward en Feedback**

<ins>Feedforward:</ins> Zorg ervoor dat een gebruikter weet wat die kan verwachten.

<ins>Feedback:</ins> Laat zien dat een interactie gelukt is.

> Feedforward - Knop veranderd van kleur bij het hoveren

> Feedback - Als je klikt op de knop, dan gebeurt er iets

**User Story**

Een User Story is een korte beschrijving (story) van wat een gebruiker (user) wil. Het is een kort verhaaltje, geschreven vanuit de gebruiker, en het maakt duidelijk wat een gebruiker wil.
>Als een online shopper, wil ik de mogelijkheid hebben om producten te vergelijken, zodat ik de beste keuze kan maken en geld kan besparen.

<img width="200" alt="user-story" src="https://github.com/user-attachments/assets/ed1cec6e-d23f-4a44-9adf-0133e509cdd4" />

[Wat is een User Story?](https://agilescrumgroup.nl/wat-is-een-user-story/)

## Di 2 dec
### 9e CSS Challenge: Animations + beetje JS
[9e CSS Challenge, Animations + beetje JS, met oefeningen voor het leren en begrijpen van verschillende "Animations" via @keyframes in CSS en een klein beetje JS](https://github.com/fdnd-task/css-challenges/blob/main/docs/challenge_animate.md)

#### Animatie anatomie + @keyframes
1. Element bepalen dat gaat animeren
2. Animatie definiëren
3. Animatie aan (status van) element koppelen
4. Duur van animatie bepalen

<img width="600" alt="image" src="https://github.com/user-attachments/assets/7c677549-785c-4de9-8c8d-bd2d07186cd1" />

<ins>Keyframes niet nesten!</ins>

```CSS
@keyframes --eigennaam {           /* <-- Eigen gekozen naam */
   0% {                            /* <-- Startpunt van de animatie */
      rotate: 0deg;
   }
   50% {                            /* <-- Extra tussenstop *optioneel */
      scale: 2;
   }
   100% {                           /* <-- Eindpunt van de animatie */
      rotate: 180deg;
   }
}

div:hover {
   animation-name: --eigennaam;     /* <-- Zelfde naam als gekozen voor de @keyframes */
   animation-duration: 1s;          /* <-- Hoe lang het duurt voor de animatie voledig is uitgeoerd */
   animation-timing-function: ease; /* <-- Standaard, Tempo van versnelling van animatie */
   animation-fill-mode: fowards;    /* <-- Dan blijft de animatie bij 100% */
   pointer-events: none;            /* <-- Luistert element niet meer naar de muis */
   animation-play-state: running;   /* <-- Element blijft door gaan in animatie als je hovert, bij standaard element 'animation-play-state: paused;' toevoegen */
}

rotate: 20deg;    /* <-- Standaard draaid z-as */
rotate: x 20deg;  /* <-- Draaid x-as */
rotate: y 20deg;  /* <-- Draaid y-as */

perspective: 2em; /* <-- Hoe kleiner getal, hoe groter perspectief */

```

#### Prefers-reduced-motion

<img width="600" alt="image" src="https://github.com/user-attachments/assets/03b2d310-f43f-46b5-a322-6526d46fd0b0" />

#### Keyframes graph

<img width="600" alt="image" src="https://github.com/user-attachments/assets/7b7112ca-ddca-4072-8e4d-f2915682bcd6" />

<img width="600" alt="image" src="https://github.com/user-attachments/assets/9c6be7d6-c43f-4a8b-bb37-b44a52294af8" />

#### JS Animation events

[Meer uitleg onderaan pagina van workshop](https://github.com/fdnd-task/css-challenges/blob/main/docs/pres/FDND-CSSchallenge9-Animations-intro.pdf)

<img width="600" alt="image" src="https://github.com/user-attachments/assets/8a102e04-86d1-4352-a168-fac0f0c28060" />

## Wo 3 dec
### Programming User Interaction
[Uitleg over Programming User Interaction](https://github.com/fdnd-task/fix-the-flow-interactive-website/blob/main/docs/programming-user-interaction.md)

#### Console en Dom
Met JavaScript heb je toegang tot het volledige Document Object Model (de DOM). Alle HTML die je schrijft, wordt als een boomstructuur (een tree) door de browser intern bijgehouden.

Voorbeelden van codes in console van browser schrijven:
```JS
$0                                          // Laat het meest recente geselecteerde element of JS object zien
document.querySelectorAll('*').length       // Laat de hoeveelheid elementen van de pagina zien
$0.classList.add('awesome')                 // Voegt een class 'awesome' aan het meest recente geselecteerde element of JS object toe
console.log($0)                             // Checkt het meest recente geselecteerde element of JS object op veranderingen
$0.hidden = true / $0.hidden = false        // Voegt toe of haalt een 'hidden'-attribuut weg van de HTML
$0.textContent = 'JS is nog steeds tof!'    // Veranderd text in element naar 'JS is nog steeds tof!'

document.documentElement.style.setProperty("--primary-color", "#FFFF00") // Veranderd de custom-property naar een andere waarde
```

#### JS 3 stappenplan
[JS 3 stappenplan](https://github.com/fdnd-task/fix-the-flow-interactive-website/blob/main/docs/programming-user-interaction.md#het-3-stappenplan-waarmee-je-bijna-alles-kan)

Stap 1: Element in de DOM selecteren
```JS
let showMoreButton = document.querySelector(".show-more"); // <-- 'showMoreButton' is eigen naam '.show-more' is een class
```

Stap 2: Event koppelen
Wachten op het click event; je wilt dat er iets gebeurt als iemand op jouw button klikt.
```JS
showMoreButton.addEventListener('click', doSomething); // <-- 'doSomething' is weer een eigen naam
```

Stap 3: Feedback tonen met een CSS class
```JS
function doSomething () {
   showMoreButton.classList.add("info-visible")
}
```

In veel gevallen kan het handig zijn om console.log() te gebruiken, en het resultaat te inspecteren:
```JS
// 1. Selecteer de button waarmee ik mijn menu open
let button = document.querySelector('button')

// Even dubbelchecken of ik wel de juiste button geselecteerd heb..
console.log(button)

// 2. Wacht tot iemand erop klikt
button.addEventListener('click', function() {
    // 3. Verander de class van mijn <nav>, zodat deze zichtbaar wordt
    document.querySelector('nav').classList.add('nav-visible')
})
```
## Do 4 dec

## Vrij 5 dec
### Code/Design review Programming User Interacion
[Uitleg over Code/Design review Programming User Interacion](https://github.com/fdnd-task/fix-the-flow-interactive-website/blob/main/docs/code-design-review-programming-user-interaction.md)

Feedback die ik heb gekregen:
- [Gebruik const ipv let JS - Branco](https://github.com/SieuwkeSheta/fix-the-flow-interactive-website/issues/16)
- [Code/Design review Programming User Interacion - Heba en Ke](https://github.com/SieuwkeSheta/fix-the-flow-interactive-website/issues/17)

Feedback die ik heb gegeven samen met Kayleigh:
- [Code Programming User Interacion](https://github.com/mohamedelib/fix-the-flow-interactive-website/issues/16) en [Design Programming User Interacion](https://github.com/mohamedelib/fix-the-flow-interactive-website/issues/17) review - Mohamed
- [Code Programming User Interacion](https://github.com/hebaahx/fix-the-flow-interactive-website/issues/11) en [Design Programming User Interacion](https://github.com/hebaahx/fix-the-flow-interactive-website/issues/12) review - Heba
- [Code Programming User Interacion](https://github.com/KeBiemen/fix-the-flow-interactive-website/issues/11) en [Design Programming User Interacion](https://github.com/KeBiemen/fix-the-flow-interactive-website/issues/12) review - Ke
- [Code Programming User Interacion](https://github.com/meemo99/fix-the-flow-interactive-website/issues/12) en [Design Programming User Interacion](https://github.com/meemo99/fix-the-flow-interactive-website/issues/13) review - Oumaima
- [Code Programming User Interacion](https://github.com/Mouaad020/fix-the-flow-interactive-website/issues/18) en [Design Programming User Interacion](https://github.com/Mouaad020/fix-the-flow-interactive-website/issues/19) review - Mouad

***

## Ma 8 dec
### User interface events

- [Uitleg over User Interface events](https://github.com/fdnd-task/fix-the-flow-interactive-website/blob/main/docs/user-interface-events.md)
- [Deeltaak UI events](https://github.com/fdnd-task/ui-events/blob/main/docs/INSTRUCTIONS.md)

>Op websites zijn veel verschillende vormen van interactie met gebruikers mogelijk. Deze worden User Interface Events (UI Events) genoemd. Als frontender wordt je geacht deze events te beheersen, en goede feedback te geven.

- [Live website UI events](https://sieuwkesheta.github.io/ui-events/)
- [Figma wireflow's en breakdown schetsen](https://www.figma.com/design/8iBzJs149BulqsSIb5iyZg/UI-Events---interacties?node-id=0-1&p=f&t=mNbyaAk6MLBmkoac-0)
- [Issues behorende bij de UI events](https://github.com/SieuwkeSheta/ui-events/issues)

**Bronnen:**
- [Mouse Events in Javascript @ Kirupa](https://www.kirupa.com/html5/mouse_events_in_javascript.htm)
- [Element: mouseover event @MDN](https://developer.mozilla.org/en-US/docs/Web/API/Element/mouseover_event)
- [Working with the Keyboard @ Kirupa](https://www.kirupa.com/html5/keyboard_events_in_javascript.htm)
- [KeyboardEvent: key property @MDN](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/key)

## Di 9 dec
### 10e CSS Challenge: :has()
[10e CSS Challenge, :has(), met oefeningen voor het leren en begrijpen van ":has()" in CSS](https://github.com/fdnd-task/css-challenges/blob/main/docs/challenge_has.md)

Basis:

<img height="300" alt="image" src="https://github.com/user-attachments/assets/fbea8e21-c0a8-4d97-96d6-4d2ae0d966ae" />

<img height="300" alt="image" src="https://github.com/user-attachments/assets/0153674a-5665-4230-9fa6-4072f82f4f99" />


Child-selector met status:

<img height="300" alt="image" src="https://github.com/user-attachments/assets/2becbc94-7116-48eb-b968-c7ddef682fed" />

<img height="300" alt="image" src="https://github.com/user-attachments/assets/8bdd35f3-5674-4174-9fa8-d7395cc5fe20" />

<img height="300" alt="image" src="https://github.com/user-attachments/assets/03196aa2-0186-4707-b9fc-b03cd2259717" />

Extra's:

<img height="300" alt="image" src="https://github.com/user-attachments/assets/07d06092-fee7-4b4d-aa6c-7cf5d8bfdbd9" />

<img height="300" alt="image" src="https://github.com/user-attachments/assets/d5979f62-b53d-44b3-a563-cc86e7445531" />

<img height="300" alt="image" src="https://github.com/user-attachments/assets/51c0fe0b-8970-4f2c-9e1c-101106f12593" />

<img height="300" alt="image" src="https://github.com/user-attachments/assets/7691a1d3-f353-4ded-95a9-c42a01fc2618" />

## Wo 10 dec
### Forms en states met JS

[Uitleg over Forms en states met JS](https://github.com/fdnd-task/fix-the-flow-interactive-website/blob/main/docs/form-states.md)

## Do 11 dec

## Vrij 12 dec
### Code/Design review User Testing
[Uitleg over Code/Design review User Testing](https://github.com/fdnd-task/fix-the-flow-interactive-website/blob/main/docs/code-design-review-user-testing.md)

Let tijdens het testen op de volgende punten:
- **Moedig gebruikers aan om hardop te denken**: Laat ze hun gedachten uitspreken terwijl ze de taak uitvoeren. 
- **Blijf neutraal**: Beïnvloed gebruikers niet.
- **Observeer zonder in te grijpen**: Het is verleidelijk om uitleg te geven als je ziet dat iemand vastloopt, maar juist door te observeren ontdek je waar je ontwerp tekortschiet.
- **Stel open vragen**: Als een gebruiker iets vraagt, beantwoord dan niet direct, maar vraag door. Bijvoorbeeld:
>Gebruiker: Moet ik op deze knop klikken?
>Jij: Wat denk je dat er gebeurt als je erop klikt?


[Link naar 1e testresultaten van de User test](https://github.com/SieuwkeSheta/fix-the-flow-interactive-website/issues/11#issuecomment-3645754240)

[Link naar 2e testresultaten van de User test](https://github.com/SieuwkeSheta/fix-the-flow-interactive-website/issues/11#issuecomment-3646035070)

### We ❤️ Web - Brian Bors - van [Accessibility.nl](http://accessibility.nl/)
<img height="500" alt="image" src="https://github.com/user-attachments/assets/e4e90800-7dcc-4215-9ed5-d5039bf5d88b" />

***

## Ma 15 dec
### Navigeren en Labels
[Uitleg over Navigeren en Labels](https://github.com/fdnd-task/fix-the-flow-interactive-website/blob/main/docs/navigeren-en-labels.md)

Navigatie is de manier waarop de gebruiker door een website kan surfen en zoeken.

>Uit het boek _Designing Web Navigation_ van James Kalbach:
>- Navigatie geeft toegang tot de informatie op een website
>- Navigatie toont waar je bent op een website
>- Navigatie toont waar de website over gaat
>- Navigatie laat het merk zien
>- Navigatie zorgt voor geloofwaardigheid

Hoe ontwerp je goede labels?
- **Begrijpbare terminologie**: ‘gebruikersnaam’ i.p.v. ‘userid’
- **Gebruik precieze en nauwkeurige woorden**: Precieze woorden is dus niet ‘voer gegevens in’, maar benoem welke gegevens moeten worden ingevuld, wees concreet.
- **‘Do...with’**: Mensen zijn taakgericht, dus “Print deze brief”, “Koop festival tickets”.
- **Labels niet laten overlappen**: Labels mogen niet overlappen (qua betekenis)

### Straatnaambordjes en Bewegwijzering
Op de website van Ziggo.nl zijn het logo, de titel van de pagina en het oranje menu-item straatnaambordjes, ze geven aan waar de gebruiker zich bevindt. Bewegwijzering zijn bijvoorbeeld de menu-items, daarmee kan een gebruiker ergens 'naartoe':

<img width="500" alt="image" src="https://github.com/user-attachments/assets/29df1db9-ab7a-47e6-a816-b513ddee98cc" />

>Users spend most of their time on other sites. This means that users prefer your site to work the same way as all the other sites they already know. － Jacob's law

## Di 16 dec
### 11e CSS challenge over Scroll-Driven Animations
[Voorbeeld code pen (werkt in Chrome) - @Sidney en Anouk](https://codepen.io/Sidopjescherm/pen/EaKzrRR)

[Code pen om in te werken - @Sidney en Anouk](https://codepen.io/Sidopjescherm/pen/bNpPEpx)

[Scroll-driven Animations in CSS - @Webkit](https://webkit.org/blog/17101/a-guide-to-scroll-driven-animations-with-just-css/)

### Laatste Sprint Review Opdrachtgever | Ad Connect
[Link gemaakte website](https://sieuwkesheta.github.io/fix-the-flow-interactive-website/)

<img width="800" alt="all-devices-black(4)" src="https://github.com/user-attachments/assets/f77f4a0b-8ec6-4135-afd5-3bc43ed79da5" />

*Mockup van nieuws-pagina*

<img width="200" alt="image" src="https://github.com/user-attachments/assets/07146da5-fca5-4e5f-a083-e0457d51d7a4" />
<img width="400" alt="image" src="https://github.com/user-attachments/assets/322aecaf-12e6-439e-8c83-6240286ccd09" />

_Screenshots ontwerp in [figma](https://www.figma.com/design/6u38mXyN7LNhYCBArOF9TJ/Wireflow-filter-nieuwspagina--Ad-Connect?node-id=0-1&t=wtnDhfSvL6Hr19OU-1)_

Feedback Erwin van de Beer en Mariëtte Muris
- [ ] Filter naam veranderen van 'Nieuw binnen Ad opleidingen' naar 'Nieuwe Ad opleidingen'
- [ ] Op nieuws pagina knoppen naar meerdere pagina's aanmaken
- [ ] Active state van nieuws-pagina

## Wo 17 dec
## Do 18 dec
## Vrij 19 dec | 🎄End of the year party🎄





