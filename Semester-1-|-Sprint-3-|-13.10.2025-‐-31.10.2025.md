## Ma 13 okt
### Sprint planning 

[Sprint planning](https://github.com/fdnd-task/all-human-accessible-website/blob/main/docs/sprint-planning.md)

### Toegankelijkheid en WCAG Audit

Toegankelijkheid is belangrijk voor iedere gebruiker, maar zeker voor mensen die (tijdelijk) beperkt zijn.
Voorbeelden:
- Mensen met een beperkt zicht
- Mensen die kleurenblind zijn
- Mensen die alleen een toetsenbord gebruiken, om welke reden dan ook

Een goede toegankelijke website voldoet aan de [_Web Content Accessibility Guidelines_](https://www.w3.org/TR/WCAG22/) van het W3C. Op de website van [de A11Y Project](https://www.a11yproject.com/checklist/) staat een checklist waar je website aan moet voldoen.

Voor het doen van een WCAG Audit:
- [Lighthouse Accessibility test](https://github.com/fdnd-task/wcag-audit/blob/main/docs/INSTRUCTIONS.md)
- [Handmatige test](https://web.dev/articles/how-to-review)

Voorbeelden van 'moeilijke' WCAG richtlijnen:
- De website moet met een toetsenbord te navigeren zijn
- `<img>`-elementen moeten een duidelijke `[alt=""]`-attribuut hebben zodat mensen met een beperkt zicht weten wat er bedoeld word met de img
- De website moet met een screenreader te navigeren zijn

[Link naar WCAG Audit test op website 'Kinderboerderij 't Brinkie'](https://github.com/SieuwkeSheta/wcag-audit/wiki/WCAG-Audit-test-%E2%80%90-Kinderboerderij-'t-Brinkie)

## Di 14 okt
### CSS Challenge #6 Color
[6e CSS Challenge, Color, met oefeningen voor het leren en begrijpen van de verschillende "Color" elementen in CSS](https://github.com/fdnd-task/css-challenges/blob/main/docs/challenge_colors.md)

<img width="600" alt="image" src="https://github.com/user-attachments/assets/277624a9-11a3-4a68-a3d5-b8b1907a511a" />



**Alpha = Transparantie**

#### Verschillende kleur-codes
Verschillende manieren om kleur in code te verwerken:

- RGB
<br>Red Green Blue
```CSS
color: rgb(255 0 0); <-- Rood
color: rgb(255 0 0 / 0.5); <-- Rood Alpha
```

- HSL
<br>Hue Saturation Lightness
```CSS
color: hsl(279deg 100% 50%); <-- 'deg' is optioneel
```
<img width="400" alt="image" src="https://github.com/user-attachments/assets/cfcf4641-a602-4246-941b-9de5091a338c" />

<br>
<br>

- HEX
<br> #RRGGBBAA of #RGBA
```CSS
color: #FF009999; <-- #RedRed GreenGreen BlueBlue AlphaAlpha
of
color: #F099; <-- #Red Green Blue Alpha
```
<img width="400" alt="image" src="https://github.com/user-attachments/assets/9867a374-c51d-447f-92bf-69c140df527e" />

<br>
<br>

- Display-p3
<br>Meer kleuren weergeven
```CSS
color: color(display-p3 1 0 0 / .5) <-- display-p3 R G B A
```
<img width="400" alt="image" src="https://github.com/user-attachments/assets/9debb908-4e9d-4712-9052-05059812ac82" />

<br>
<br>

- Rec2020
<br>Meer kleuren weergeven, wordt nog niet op elk apparaat ondersteund
```CSS
color: color(rec2020 1 0 0 / .5) <-- rec2020 R G B A
```
<img width="400" alt="image" src="https://github.com/user-attachments/assets/a57d2135-27c5-4561-953c-dd8768c12372" />

<br>
<br>

- okLCH
<br>Kleur te definiëren in een color gamma: Luminance Chroma Hue
```CSS
color: oklch(0.6426 0.2426 25.67 / .5) <-- Luminance Chrome Hue / Alpha
```
<img width="400" alt="image" src="https://github.com/user-attachments/assets/e0782de2-8ec1-4b36-b65f-9d7c523fc46c" />

#### Gradients met een andere gamut
<img width="400" alt="image" src="https://github.com/user-attachments/assets/ba466ccd-4f71-49c0-b142-aecc34e14863" />

```CSS
linear-gradient(
  90deg in oklch,
  kleur,
  kleur
);
```
of
```CSS
linear-gradient(
  90deg in oklch longer hue,
  kleur,
  kleur
);
```

#### Light- & Darkmode en Custom properties

[Link naar uitleg over Light & Dark-mode](https://github.com/fdnd-task/css-challenges/blob/main/docs/pres/FDND-CSSchallenge6-lightdark-intro.pdf)

Om donkere stylesheet/modes aan te zetten
```CSS
html { (of:root)
   color-scheme: light dark;
}
```

CSS Custom properties, 1 waarde veranderen en alles is aangepast
```CSS
:root {
   --merk-kleur: yellow;
}

h1 {
   color: var(--merk-kleur);
}
```
Nieuwe manier om een lichte en donkere kleur voor custom property te definiëren:
```CSS
:root {
   color-scheme: light dark;

   --merk-kleur: light-dark(yellow, green);
}
h1 {
   color: var(--merk-kleur);
}
```

## Wo 15 okt
### User Experience van HTML

[Workshop use experience van HTML](https://github.com/fdnd-task/all-human-accessible-website/blob/main/docs/user-experience-van-html.md)

Verschillende (interactieve) HTML-elementen in een browser:

- Links
```HTML
<a href="ux.html">UX van HTML</a> <-- 'href=""' Is voor het linken van url's
<a href="ux.html">UX van HTML</a>
```






