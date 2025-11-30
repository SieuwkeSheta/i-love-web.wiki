## Ma 10 nov
### Sprint planning 

[Sprint planning](https://github.com/fdnd-task/look-and-feel-corporate-identity/blob/main/docs/sprint-planning.md)

### Styleguide, Interface inventory en begin Gedeelde Stylesheet
[Uitleg over Stylguides en Interface inventories](https://github.com/fdnd-task/look-and-feel-corporate-identity/blob/main/docs/styleguide.md)

[Uitleg gedeelde Stylesheet](https://github.com/fdnd-task/look-and-feel-corporate-identity/blob/main/docs/styleguide.md#gedeelde-stylesheet-maken)

Een styleguide is essentieel voor het begrijpen en toepassen van een huisstijl. Een styleguide geeft voorbeelden en uitleg over hoe iets eruit moet zien. Een styleguide helpt bij het ontwerpen en bouwen van een website, zodat de verschillende elementen consistent worden toegepast.

Interface inventory (een verzameling van alle gemaakte interface elementen):
- Typografie
- Images
- Media (video's of audio's)
- Buttons
- Formulier elementen (onderandere zoekbalken of tekstvakken)

[Interface inventory, Styleguid en Team Canvas van mijn team](https://www.figma.com/design/tbFWADDE5FfJ5oevUHOkRn/Interface-inventory?node-id=0-1&t=XosmDQMwO6k68SWX-1)

<img width="400" alt="image" src="https://github.com/user-attachments/assets/2ecb6826-5eb3-407e-b76a-b279eaa4364a" />

_Screenshot Figma: Interface inventory van alle icons die gebruikt zijn op de websites van onze projecten_

## Di 11 nov
### 7e CSS Challenge: Fonts
[7e CSS Challenge, Fonts, met oefeningen voor het leren en begrijpen van verschillende "Font" elementen in CSS](https://github.com/fdnd-task/css-challenges/blob/main/docs/challenge_typografie.md)

#### Web safe fonts
'Web safe fonts' is een verzameling fonts die standaard op bijna alle besturingssystemen geïnstalleerd staat. [Overzicht van web safe fonts](https://web.mit.edu/jmorzins/www/fonts.html)

Voorbeeld met **Verdana met Fallbacks**:
```CSS
h1 {
  font-family: Verdana, Arial, sans-serif;
}
```
<img width="400" alt="image" src="https://github.com/user-attachments/assets/b33e3cbe-dbc1-4108-abd0-adfd40679041" />

#### Font services
Er zijn verschillende <ins>diensten die</ins> andere <ins>fonts</ins> (dan de web safe fonts) <ins>aanbieden</ins>.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/8e007587-cd1e-438c-a4d1-1edb79dd49cf" />

De fonts van font services kun je downloaden door een klein stukje code aan je HTML(of CSS of JS) toe te voegen. Daarna kun je ze in je CSS gebruiken.

Voorbeeld code:
```HTML
HTML
<head>
  <link rel="preconnect" href="https//fonts.googleapis.com">

  <link href="/styles/style.css" rel="stylesheet">
</head>
```
```CSS
CSS
h1 {
  font-family: 'Gluten', cursive;
}
```

> Nb. De Google fonts API is makkelijk maar illegaal in Europa (AVG/GDPR).

> Nb. Font zijn best groot. Downloaden kost tijd, energie en geld. Steeds meer mensen blokkeren á la een ad blocker het downloaden van font services (zeker van Google fonts).


#### Font-face
'Font-face' download het font op de gebruikers besturingssysteem.

Voorbeeld code: 
```CSS
@font-face {
  font-family: 'disney';
  src: url('../fonts/disney.woff2');
}

h1 {
  font-family: 'disney';
}
```

<img width="400" alt="image" src="https://github.com/user-attachments/assets/f832eac2-39e3-490b-8d6a-39f1bd803d79" />

Voorbeeld meerdere fontvarianten: **<ins>Let op! zelfde naam gebruiken</ins>**
```CSS
normal
@font-face {
  font-family: 'disney';
  src: url('../fonts/disney.woff2');
  font-weight: 400;
}

bold
@font-face {
  font-family: 'disney';
  src: url('../fonts/disney.woff2');
  font-weight: 700;
}

italic
@font-face {
  font-family: 'disney';
  src: url('../fonts/disney.woff2');
  font-style: italic;
}

italic bold
@font-face {
  font-family: 'disney';
  src: url('../fonts/disney.woff2');
  font-style: italic;
  font-weight: 700;
}
```
#### Variabele fonts / Custom fonts

<img width="500" alt="image" src="https://github.com/user-attachments/assets/8efab6cf-caa1-4431-b8aa-1b512ea95376" />

## Wo 12 nov
### CSS Strategieën

[Uitleg over CSS Strategieën](https://github.com/fdnd-task/look-and-feel-corporate-identity/blob/main/docs/stylesheet.md#css-strategie)

#### Custom Properties
Custom Property hoort bij `Selectors`
1. Global <-- root-element / html-element / body | op <ins>alle</ins> elementen | Goede naamgeving is belangrijk!
2. Scoped <-- selectors | <ins>alleen</ins> binnen de selectie
3. Fallback <-- default waarde indien custom property niet aanwezig is
4. Aanpasbaar <-- Overschijven kan in een selectie en media queries 

#### Css principes, Specifity 
<img width="400" alt="image" src="https://github.com/user-attachments/assets/06c147d3-6d24-4c89-a894-da8dfc0ae904" />

[Uitleg over CSS Specifity](https://github.com/fdnd-task/look-and-feel-corporate-identity/blob/main/docs/stylesheet.md#specificity)

[CSS-tricks uitleg 'Specifity'](https://css-tricks.com/specifics-on-css-specificity/)

Browsers berekenen welke style het belangrijkst is en wordt uitgevoerd.

- En een inline-style krijgt een _weight_ van `1 0 0 0`.
```HTML
<h1 style="color:blue;">A Blue Heading</h1>
```
- Een ID selector krijgt een _weight_ `0 1 0 0`.
```HTML
<h1 id="color-blue">A Blue Heading</h1>
```
```CSS
#color-blue {
  color: blue;
}
```
- Een class selector krijgt een _weight_ `0 0 1 0`.
```HTML
<h1 class="color-blue">A Blue Heading</h1>
```
```CSS
.color-blue {
  color: blue;
}
```
- Een element selector is het minst specifiek en krijgt een _weight_ van `0 0 0 1`.
```HTML
<h1>A Blue Heading</h1>
```
```CSS
h1 {
  color: blue;
}
```

## Do 13 nov

## Vrij 14 nov
### Code/Design Review Stylesheet
[Uitleg over Stylesheet code/design review](https://github.com/fdnd-task/look-and-feel-corporate-identity/blob/main/docs/code-design-review-stylesheet.md)

Feedback die ik heb gekregen samen met mijn team:
- [Code en Design review Stylesheet - Isaac, mohamed & Emre](https://github.com/JamieVos991/look-and-feel-styleguide/issues/3)
- [Code en Design review Stylesheet - Alisa](https://github.com/JamieVos991/look-and-feel-styleguide/issues/10)

Feedback die ik heb gegeven samen met mijn team:
- [De Buurtcampus, klas 1J](https://github.com/toasterbath0758/look-and-feel-styleguide-BCK/issues/9#issuecomment-3531862781)
- [Embassy of the Free Mind, klas 1I](https://github.com/Kayleighhhhh/look-and-feel-styleguide/issues/8)

**Wat heb je gezien bij een ander team wat in de gezamenlijke styleguide opgenomen gaat worden?**
- Uitleg waar de kleuren ongeveer gebruikt voor worden
- Een button in de searchbar

***

## Ma 17 nov
### Typografie en leesbaarheid
[Uitleg over Typografie en leesbaarheid](https://github.com/fdnd-task/look-and-feel-corporate-identity/blob/main/docs/typografie-en-leesbaarheid.md)

#### Basis tips voor leesbare typografie:
- Tekst minimaal `16px`
- Tussen 10 en 12 woorden op een lijn <-- <ins>Niet langer</ins> dan `40em`
- `line-height` op 1.4 / 140% <-- Op darkmode mogelijk grotere `line-height`
- <ins>Gebruik geen</ins> `text-transform: uppercase`
- Gebruik altijd een `text-align: left`

#### Font-family (+ fallbacks) en lettertypes
Met de property font-family kan je de browser 'vertellen' welke fonts je wilt gebruiken, via een <ins>font stack</ins>. 
```CSS
body {
  font-family: 'Open Sans', Arial, sans-serif;
}
```
>Eerst probeert de browser een extern font te gebruiken, `Open Sans`. Als dat font niet lukt, mag de browser een systeem-font gebruiken, `Arial`. Als dat font niet bestaat, dan mag de browser zelf een generiek `sans-serif` font gebruiken.

Verschillende generieke fonts:
- Serif fonts <-- (Schreef-letters) hebben kleine uitsteeksels aan de stokken en staarten
- Sans-serif fonts <-- (Schreefloze-letters) hebben rechte lijnen zonder uitsteeksels
- Monospace fonts <--Letters zijn allemaal even breed
- Cursive fonts <-- Immiteert een menselijk handschrift
- Fantasy fonts <-- Zijn decoratief en speels

<img width="500"  alt="image" src="https://github.com/user-attachments/assets/578ec5e3-c0cd-467e-ba28-ba0a2dd5dad7" />

#### CSS Units
- Absolute length units (zijn niet geschikt voor het web): `px`, `cm` en `mm` 
- Font-relative length units: `em`, `rem` en `ch`
- Viewport relative units en Container units: `vw`, `cqw`, `dvw` en `vmax`

## Di 18 nov
### 8e CSS Challenge: States van buttons, controls en co (Formulier elementen)
[8e CSS Challenge, States van buttons, controls en co, met oefeningen voor het leren en begrijpen van verschillende "States" van buttons en formulier-elementen in CSS](https://github.com/fdnd-task/css-challenges/blob/main/docs/challenge_states.md)

#### States van buttons, links, inputs, checkboxes & radio buttons, ranges, selects en formfields
[Uitleg over meerdere soorten states](https://github.com/fdnd-task/css-challenges/blob/main/docs/pres/FDND-CSSchallenge8-States-intro.pdf)

Buttons

<img width="500" alt="image" src="https://github.com/user-attachments/assets/b11aeca9-12ec-4d26-86fa-885dc1f205ce" />

Links

<img width="500" alt="image" src="https://github.com/user-attachments/assets/392acb66-5eaf-4bfe-9cb3-89a7827534b8" />

Inputs

<img width="500" alt="image" src="https://github.com/user-attachments/assets/93f9c989-db89-4528-984b-61c92fb25cc7" />

Form, fieldsets en legends

<img width="500" alt="image" src="https://github.com/user-attachments/assets/0b86b31b-53fd-4a99-a940-3463c3fd66c5" />

## Wo 19 nov
### Formulier opmaak
[Uitleg over formulier opmaak](https://github.com/fdnd-task/look-and-feel-corporate-identity/blob/main/docs/formulieren.md)

[Voorbeelden van input elementen in mijn 'I love Web' aan de hand van vragen](https://sieuwkesheta.github.io/i-love-web/form-types-and-attributes.html)
Rode vragen zijn nog niet af!

## Do 20 nov

## Vrij 21 nov
### Code/Design Review - Huisstijl toepassen
[Uitleg over de code en design review](https://github.com/fdnd-task/look-and-feel-corporate-identity/blob/main/docs/code-design-review-huisstijl-toepassen.md)

Reviews die ik heb gehad:
- [Code review](https://github.com/SieuwkeSheta/look-and-feel-corporate-identity/issues/14)
- [Design review](https://github.com/SieuwkeSheta/look-and-feel-corporate-identity/issues/15)

Reviews die ik heb gegeven samen met mijn team:
- [Code review Bronx](https://github.com/bronxpostma13/look-and-feel-corporate-identity/issues/1#issuecomment-3562135876)
- [Design review Bronx](https://github.com/bronxpostma13/look-and-feel-corporate-identity/issues/2)
- [Code review Lynn](https://github.com/lynnvdbo/look-and-feel-corporate-identity/issues/12)
- [Design review Lynn](https://github.com/lynnvdbo/look-and-feel-corporate-identity/issues/13)
- [Code review Jamie](https://github.com/JamieVos991/look-and-feel-corporate-identity/issues/7)
- [Design review Jamie](https://github.com/JamieVos991/look-and-feel-corporate-identity/issues/8)

### We ❤️ Web - Trystian Offerman (van Decathlon) - Werken met Styleguides, Design Systems en Componenten

**Decathlon Digital** - Voor het bijhouden van de design systems

Upper funnel:
- Home
- Search

Lower funnel:
- Basket
- Checkout
- Login

Gebruikte interface frameworks:
- Next.js --> SEO (Server-side rendering)
- React
- Ts

_Liever zo min mogelijk frameworks_

Waarom een 'Design System'?
Consistent, efficiënt, schaalbaar, verbeterde samenwerking, toegankelijkheid en onboarding training wordt makkelijker
> Code standaard om overal dezelfde styling te hebben

***

## Ma 24 nov
### Layout en compositie - Gestalt principes
[Uitleg over Gestalt principes toepassen in je ontwerp](https://github.com/fdnd-task/look-and-feel-corporate-identity/blob/main/docs/layout-en-compositie.md)



#### Law of Common Region
<img width="500" alt="image" src="https://github.com/user-attachments/assets/b4f64b0c-f9b5-4541-82c4-c8ff37d99032" />

_Law of Common Region, de wet van een gedeelde area met duidelijke grenzen_

[Gebruik van wet in ontwerp](https://github.com/SieuwkeSheta/look-and-feel-corporate-identity/issues/19)

Uiting:
- Gebruik van borders
- Gebruik van achtergrondkleur

Bronnen:
- [lawsofux.com/law-of-common-region](https://lawsofux.com/law-of-common-region/)
- [The Principle of Common Region: Containers Create Groupings, by Aurora Harley](https://www.nngroup.com/articles/common-region/)

#### Law of Proximity
<img width="500" alt="image" src="https://github.com/user-attachments/assets/aac46e8b-ad64-4794-bc42-e6946f8a8c38" />

_Law of Proximity, de wet van de nabijheid_

[Gebruik van wet in ontwerp](https://github.com/SieuwkeSheta/look-and-feel-corporate-identity/issues/20)

Uiting: 
- Elementen bij elkaar zetten

Bronnen:
- [lawsofux.com/law-of-proximity](https://lawsofux.com/law-of-proximity/)
- [Proximity Principle in Visual Design, by Aurora Harley](https://www.nngroup.com/articles/gestalt-proximity/)

#### Law of Similarity
<img width="500" alt="image" src="https://github.com/user-attachments/assets/6f262667-9f7c-4e73-bccd-79584cd35591" />

_Law of Similarity, de wet van gelijkheid_

[Gebruik van wet in ontwerp](https://github.com/SieuwkeSheta/look-and-feel-corporate-identity/issues/21)

Uiting:
- Kleur, vorm, maten, oriëntatie en beweging laten zien dat elementen bij elkaar horen en dezelfde functionaliteit hebben

Bronnen:
- [lawsofux.com/law-of-similarity](https://lawsofux.com/law-of-similarity/)
- [Similarity Principle in Visual Design, by Aurora Harley](https://www.nngroup.com/articles/gestalt-similarity/)

## Di 25 nov

## Wo 26 nov

## Do 27 nov
### 3e Sprint Review opdrachtgever
[Link gemaakte website](https://sieuwkesheta.github.io/look-and-feel-corporate-identity/)

<img width="1000"  alt="all-devices-black(3)" src="https://github.com/user-attachments/assets/d69af6f0-9d82-4a60-98a5-3c4d3fa8ecc1" />

_Mockup website_

<img width="200" alt="519629176-ea97a4bf-42b6-4b6b-9510-2188c582228c" src="https://github.com/user-attachments/assets/6c42a2d2-2328-4917-bb51-c721a7de3cf8" />
<img width="400" alt="519629382-3b4aa9e5-3760-4b43-ba6c-4eebae862d4e" src="https://github.com/user-attachments/assets/d08e6cc7-7f77-4974-a203-10285e0b2fa8" />

_Screenshots ontwerp in [figma](https://www.figma.com/design/awgVIMDFkdBZeVqqSh3JJN/Moodboard-Ad-Connect-13-11?node-id=0-1&t=PoMFfyNb736p9Bt2-1)_



Feedback Erwin van de Beer en Mariëtte Muris
- [ ] Contactformulier is aan elkaar (typ fout)
- [ ] Icon 'briefcase' te dikke outline
- [ ] Laatste nieuws items beter uitlijnen (mogelijk `margin-top: auto`) + Foto's allemaal gelijk maken
- [ ] Meer ruimte tussen logo's 'deelnemende hogescholen'
- [ ] 'Welkom op overlegplatform associatedegree' 
- [ ] Logo in footer extra kleur bolletje
- [ ] Nadenken over wat er in de footer gezet kan worden
- [ ] Contact formulier kleiner: naam, email en beschrijving




## Vrij 28 nov
### Retrospect sprint 4
#### Vragenlijst / Zelftest
0pnt = 🫣 | Ik ben hier nog niet aan toe gekomen

1pnt = 😅 | Ik heb hiermee geëxperimenteerd, maar ik weet nog niet goed wat dit is

2pnt = 🤓 | Ik begrijp dit, maar ik kan het nog niet (helemaal) zelfstandig toepassen

3pnt = 🍗 | I got this

1) Ik weet hoe ik met GitHub iteratief kan werken, gebruik issues en sub-issues, en ik kan uitleggen wat een fork, clone, commit, push, pull, merge en conflict inhouden. 🤓
 
2) Ik weet van HTML wat elementen, tags en attributen zijn, en hoe ik mijn HTML kan valideren, en van CSS wat selectors, properties, values, units en combinators zijn. 😅
 
3) Ik weet hoe ik Figma kan gebruiken om te variëren, hoe ik interactieve prototypes kan maken, en ik kan inschatten op welk moment ik verder ga in code. 🤓
 
4) Ik weet alle Layout Modes in CSS en eigenschappen van elke te benoemen, kan van (onderdelen van) een ontwerp bepalen welke ik inzet, en ze toepassen en combineren. 🤓
 
5) Ik weet wat de WCAG richtlijnen zijn, hoe ik een WCAG audit met automatische en handmatige tests doe, en hoe ik testresultaten kan verwerken. 🍗
 
6) Ik weet hoe ik met alleen HTML een prototype van (een deel van) een ontwerp maak, en waarom een robuust fundament belangrijk is, voordat ik volgende lagen toevoeg. 🍗
 
7) Ik weet hoe ik Mobile First ontwerp en ontwikkel, hoe ik dat kan herkennen in mijn CSS, hoe CSS nesting hierbij kan helpen, en wat het voordeel is van deze manier. 🍗
 
8) Ik weet verschillende regels voor leesbaarheid van tekst, hoe ik de typografie kan aanpassen met CSS, en welke properties en units ik wanneer in kan zetten. 🤓
 
9) Ik weet hoe kleurcontrast te maken heeft met visuele hiërarchie én met toegankelijkheid, en hoe ik dit kan testen en verbeteren. 🤓
 
10) Ik weet hoe ik een duidelijke Readme en Wiki kan opleveren, hoe ik Markdown hierin toe kan passen, hoe ik mijn werk aan een opdrachtgever presenteer tijdens een Sprint Review en hoe ik inhoudelijke feedback kan krijgen. 🍗
 
11) Ik weet wat in CSS specificity, cascade en inheritance betekenen, en kan deze onderwerpen via een schets uitleggen aan iemand anders. 🤓
 
12) Ik weet verschillende Gestalt wetten te benoemen en kan ze inzetten om ontwerpen beter (of slechter) te maken. 🍗
 
13) Ik weet hoe ik in HTML formulieren en formulierelementen maak, hoe ik validatieregels in HTML attributen meegeef, hoe ik verschillende states kan stylen met CSS en wat het verschil is tussen een placeholder en een label. 🤓
 
14) Ik weet wat Custom Properties in CSS zijn, waarom ze zo heten, hoe je ze gebruikt en dynamisch inzet, en hoe ze samenwerken met specificity, cascade en inheritance. 🤓
 
15) Ik weet de basis van programmeren, zoals variabelen, functies, loops en data types, en ik weet wat het verschil is tussen een imperatieve taal en een declaratieve taal. 😅
 
16) Ik weet wat keyframe animaties in CSS zijn, hoe je ze kunt gebruiken, hoe ze verschillen van transitions, en wanneer je wat inzet. 😅
 
17) Ik weet het verschil tussen feedback en feedforward in een User Interface, hoe die samenwerken, en hoe duidelijke labels de User Interface beter kunnen maken. 😅
 
18) Ik weet wat een gebruikerstest is, hoe je deze voorbereidt, en hoe je met een user story, testplan, scenario en observeren tot bruikbare testresultaten komt. 🫣
 
19) Ik weet hoe ik in JavaScript via het Document Object Model met querySelector, addEventListener en classList micro-interacties toe kan voegen aan mijn website. 😅
 
20) Ik weet wat UI events en event properties zijn, hoe ik verschillende UI events in JavaScript kan gebruiken, en wat een callback functie is. 🫣

Totaal aantal puntent: 36







