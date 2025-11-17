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

