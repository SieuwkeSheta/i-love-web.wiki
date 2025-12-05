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
- []()
- []()
- []()
- []()
