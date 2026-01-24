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
### 6e CSS Challenge: Color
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

[Workshop user experience van HTML](https://github.com/fdnd-task/all-human-accessible-website/blob/main/docs/user-experience-van-html.md)

[Oefenen in 'I Love Web'](https://sieuwkesheta.github.io/i-love-web/ux.html)

Verschillende (interactieve) HTML-elementen in een browser:

- Links
```HTML
<a href="ux.html">UX van HTML</a> <-- 'href=""' Is voor het linken van url's
<a href="ux.html" download="Uxlogo">UX van HTML</a> <-- 'download=""' Download the content van de url's
<a href="ux.html" target="_blank">UX van HTML</a> <-- 'target="_blank"' Laat url in nieuwe tab openen
```

- Afbeeldingen
```HTML
<img src="">UX van HTML</a> <-- 'src=""' Linkt in welk bestand/ op welke website de foto staat die je wil gebruiken
<img alt="UX van HTML">UX van HTML</a> <-- 'alt=""' Geeft een naam als de afbeelding niet te zien is
```

- Labels
```HTML
<li><label><input type="checkbox"> Cyd</label></li> <-- 'label' zorgt in dit voorbeeld dat je op het checkbox en de naam kan klikken om een 'x' te zetten
```
- Details
<br>Wordt gebruikt om accordeons te maken in HTML
```HTML
<details name="faq"> 
  <summary>Moet ik al kunnen coderen?</summary> 
  <p>Nee, je hebt helemaal geen voorkennis nodig om te beginnen aan deze opleiding, we kunnen je alles leren! Als je wel al voorkennis hebt, is dat alleen maar goed, dan kunnen we je helpen je skills te verbeteren en te verdiepen in de stof.</p>
</details>
```
`<summary>` <-- staat de titel van de accordeon

`<p>` <-- staat de tekst die openklapt

- Popup
```HTML
<button popovertarget="popup">Open iets</button>

<dialog popover id="popup">
  <p>Dit staat in een popup/overlay/popover.</p>
  <p>Leuk he.</p>
  <button popovertarget="popup" popovertargetaction="hide">Sluit dit ding weer</button>
</dialog>
```
Voorbeeld van code hierboven:
Button (Open iets)
<img width="100" alt="image" src="https://github.com/user-attachments/assets/c806c78b-0e28-4484-9d1b-0a38f9a7bf1a" />

Dialog met button (Sluit dit ding weer)
<img width="200" alt="image" src="https://github.com/user-attachments/assets/0a090f52-b0b5-46b6-a3a2-375db5ca470b" />

## D0 16 okt

## Vrij 17 okt
### Code/design review

Reviews die ik heb gehad:

- [Code Design Review HTML - Tom & Jasin](https://github.com/SieuwkeSheta/all-human-accessible-website/issues/15)
- [Figma Design Review - versie 4 - Recep](https://github.com/SieuwkeSheta/all-human-accessible-website/issues/13#issuecomment-3414623289)

### We ❤️ web - Vasilis van Gemert - Inclusive Design

**Aantekeningen van college:**

Toegankelijk is niet altijd prettig/ goed

- Consider all context  --> Study situation
- Priorities content --> Priorities identity
- Be consistent --> Ignore conventions
- Add value --> Add nonsens

Voor illustraties: eerst leuke `[alt=""]`-attribuut voordat je een animatie maakt

Moet navigatie altijd boven in de website?

***

## 🍁Ma 20 okt t/m Vrij 24 okt - Herfstvakantie🍁

***

## Ma 27 okt
### Kleur en contrast

[Workshop kleur en contrast](https://github.com/fdnd-task/all-human-accessible-website/blob/main/docs/kleur-contrast.md)

- Kleur combinatie met een goed contrast: Donker op Licht

Voorgrond kleur #000000 <-- Zwart

Achtergrond kleur #FFFFFF <-- wit

<img width="300" alt="image" src="https://github.com/user-attachments/assets/7af4f5d0-46ca-4e81-8dcd-f4122ca9f031" />

_Screenshot van de 'Colour Contrast Analyzer' app_

<br>

- Kleur combinatie met geen goed contrast: Donker op Donker

Voorgrond kleur #000000 <-- Zwart

Achtergrond kleur <-- Donker rood

<img width="300" alt="image" src="https://github.com/user-attachments/assets/e5fec492-f512-40e6-9604-dd0dbe0f2b9b" />

_Screenshot van de 'Colour Contrast Analyzer' app_


- Aan welk WCAG level denk jij je te gaan houden? A, AA of AAA? Waarom?
<br>Aan level 'AA', want het is een contrast niveau dat voor de meeste gebruikers toegankelijk is. 

## Di 28 okt

## Wo 29 okt
- Schrijf 1 ding dat je anders aan gaat pakken tijdens de komende Sprint Review:
<br>Ik ga meer feedback geven aan medestudenten.

- Beschrijf 3 dingen waar je feedback op wil van de opdrachtgever tijdens de Sprint Review:

1. Of mijn nieuwe ontwerp van de sitemap een duidelijker beeld geeft van wat er op de website komen gaat.
2. Wat ze vinden van de kleur en styling van mijn hamburgermenu.
3. Wat ze vinden van mijn gebruik van plaatjes, dat was de feedback van vorige Sprint. (Meer plaatjes gebruiken)


## Do 30 okt
### 2e Sprint Review opdrachtgever | Ad Connect

[Link gemaakte website](https://sieuwkesheta.github.io/all-human-accessible-website/)

<img width="800" alt="all-devices-black(2)" src="https://github.com/user-attachments/assets/ee8cd7ae-9188-4c58-ad79-207abd66a01c" />

_Mockup website_
<br>

Feedback Erwin van de Beer en Mariëtte Muris
- [ ] Dagelijks bestuur uit footer halen
- [ ] Link 'Laatste nieuws' duidelijker maken dat het een link is
- [ ] Lachende foto volledige pagina/ of weghalen
- [ ] Hamburgermenu veranderen naar degene op originele website
- [ ]  Nog steeds een 'call to action' toevoegen

## Vrij 31 okt
### Niveaumatrix FDND Semester 1 - Statische Web

[Niveaumatrix website](https://niveaumatrix.fdnd.nl/)

1. **Methodisch handelen:** Laat zien dat je aangeboden richtlijnen en manieren van werken volgt en die toepast op je eigen projecten.
2. **Samenwerken:** Laat zien dat je in een team kunt werken en elkaar feedback kunt geven.
3. **Communiceren:** Laat zien dat je met andere mensen kunt praten over je projecten in begrijpelijke taal. 
4. **Probleemoplossend vermogen:** Laat zien dat je problemen in je projecten kunt vinden en aanpassen aan de hand van de aangeboden richtlijnen. 
5. **Lerend vermogen:** Laat zien dat je nieuwe aangeboden informatie/ manieren van werken kunt toepassen op je projecten.

