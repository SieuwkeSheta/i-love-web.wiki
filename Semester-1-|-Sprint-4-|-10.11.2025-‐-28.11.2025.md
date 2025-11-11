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




 