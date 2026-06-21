## Ma 13 apr
### Performance
- [Uitleg over Performance](https://github.com/fdnd-task/user-experience-enhanced-website/blob/main/docs/performance.md)

>[!NOTE]
>RAPPE principes = 
>- Responsive
>- Accessibility
>- Performance
>- Progressively Enhanced

"Voor frontenders heeft performance alles te maken met hoe browsers websites op het scherm toveren. Heel simpel gezegd: HTML en CSS worden via het Document Object Model (DOM) en het CSS Object Model (CSSOM) gecombineerd tot een render tree. Hoe eerder de browser de HTML en CSS tot z'n beschikking heeft, des te sneller de site voelt."

<img width="500" alt="image" src="https://github.com/user-attachments/assets/86487bd1-dc77-40b8-a043-65a3fcdc9b28" />

>_Render tree_

>[!NOTE]
>[Critical rendering path](https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/Critical_rendering_path) = De stappen die de browser doorloopt om CSS, HTML en JS in pixels om te zetten

## Vrij 17 apr
### Performant / Responsive images
- [Uitleg over performant/ responsive images](https://github.com/fdnd-task/user-experience-enhanced-website/blob/main/docs/performant-images.md)
"Responsive images helpen de browser om het beste plaatje te kiezen voor de eindgebruiker. Daarmee houdt de browser rekening met de internet snelheid, het device en de grootte van het scherm."

#### `<picture>`-element met `srcset`-attribuut
```HTML
<picture>
    <source type="image/avif" srcset="plaatje.avif">
    <source type="image/webp" srcset="plaatje.webp">
    <img src="plaatje.png" alt="Plaatje" width="400" height="300">
</picture>
```

#### Resolution switching met `media`-attribuut
Je kunt met het `media` attribuut in het `<source>`-element verschillende varianten van dezelfde afbeelding laten tonen.

```HTML
<picture>
    <source media="(min-width: 600px)" type="image/avif" srcset="plaatje-groot.avif">
    <source type="image/avif" srcset="plaatje.avif">
    <source type="image/webp" srcset="plaatje.webp">
    <img src="plaatje.png" alt="Plaatje" width="400" height="300">
</picture>
```

#### Art direction met `media`-attribuut en `orientation`
Je kunt gebruik maken van `portrait` en `landscape`.

```HTML
<picture>
    <source media="(orientation: portrait)" type="image/avif" srcset="plaatje-portait.avif" width="300" height="400">
    <source type="image/avif" srcset="plaatje.avif">
    <source type="image/webp" srcset="plaatje.webp">
    <img src="plaatje.png" alt="Plaatje" width="400" height="300">
</picture>
```

#### Responsive Images met de Directus API
```HTML
<picture>
   <source type="image/avif" srcset="https://fdnd-agency.directus.app/assets/{{ photo.id }}?format=avif">
   <source type="image/webp" srcset="https://fdnd-agency.directus.app/assets{{ photo.id }}?format=webp">
   <img src="https://fdnd-agency.directus.app/assets/{{ photo.id }}" width="{{ photo.width }}" height="{{ photo.height }}" alt="Alternatieve tekst">
</picture>
```

### 📱The web you want💻
<img width="300" alt="shared image (6)" src="https://github.com/user-attachments/assets/e1a21f32-382b-4384-a3a1-7f64dd17ad14" />


*** 

## Ma 20 apr
### Client-Side scripting for UX
[Uitleg voor Client-Side scripting for UX](https://github.com/fdnd-task/user-experience-enhanced-website/blob/main/docs/client-side-scripting-for-ux.md)

"Om ervoor te zorgen dat jouw website met de POST interactie het altijd doet, bouw je dit eerst in HTML en Server-Side Rendering. _Daarna_ kan je de interface verbeteren—“enhancen”—met client-side JavaScript."

<img width="800" alt="image" src="https://github.com/user-attachments/assets/22c38cef-663d-43e8-aec8-282312efcca1" />

>Voorbeeld Pseudo-code van @koop 

#### Voorbeeld code van @koop

<details>
  <summary>Voorbeeld HTML/Liquid</summary>

```HTML
  <!-- Score form met action naar de route /score -->
<form method="post" action="/score">

    <fieldset>
        <legend>Team A</legend>
        <label>
            <span>Punten:</span>
            <input type="number" name="score_team_1" placeholder="score" value="{{ scores[0].score_team_1 }}">
        </label>
    </fieldset>

    <fieldset>
        <legend>Team B</legend>
        <label>
            <span>Punten:</span>
            <input type="number" name="score_team_2" placeholder="score" value="{{ scores[0].score_team_2 }}">
        </label>
    </fieldset>

    <button type="submit">Save score</button>

</form>

<!-- Scoreverloop, for-loop met dynamische data -->
<section id="score">
    <h2>Scoreverloop</h2>

    <ol>
    {% for score in scores %}        
        <li>
            Team A: {{ score.score_team_1 }}        
            <br>Team B: {{ score.score_team_2 }}        
            <br>date: {{ score.date_created | date: '%d-%m-%Y %H:%M' }}
        </li>
    {% endfor %}
    </ol>

</section>
```

</details>

<details>
  <summary>Voorbeeld Client-side javascript</summary>

```HTML

<script type="module">
// Client-side script voor enhancement
// type="module" is een feature detection,
// browsers die dat ondersteunen, ondersteunen ook fetch (en andere js methoden) 
// https://snugug.com/musings/modern-cutting-the-mustard/

  const scoreForm = document.querySelector("form")
  const formButton = document.querySelector("form button")
  const scores = document.querySelector("#score ol")

  // Als er op de submit button wordt geklikt ...
  scoreForm.addEventListener("submit", async function(event) {
    // Voorkom de standaard submit van de browser
    // Let op: hiermee overschrijven we de default Loading state van de browser...
    event.preventDefault()
    
    //Loading state tonen:
    formButton.classList.add("loading")
    formButton.textContent = "loading..."

    //formdata voorbereiden:
    let formData = new FormData(scoreForm);    

    // Data fetchen:
    // Doe een fetch naar de server, net als hoe de browser dit normaal zou doen
    // Gebruik daarvoor het action en method attribuut van het formulier
    // Stuur de formulierelementen mee
    const response = await fetch(scoreForm.action, {
      method: scoreForm.method, //POST dus
      body: new URLSearchParams(formData) // <<< Dit moet omdat server.js anders niet met de formulier data kan werken
    })

    // Data verwerken:
    // Jouw server.js geeft data terug als het posten goed gaat
    const responseData = await response.text()

    // Normaal zou de browser die HTML parsen en weergeven.
    // Maar omdat we dit nu in client-side JS doen moeten we dit zelf doen:
    // Parse de nieuwe HTML en maak onderwater een nieuw Document Object Model aan
    const parser = new DOMParser()
    const responseDOM = parser.parseFromString(responseData, 'text/html')

    // Zoek in de onderwater DOM de nieuwe state op
    const newState = responseDOM.querySelector('#score ol')

    // Overschrijf de HTML met de nieuwe HTML
    // We gaan de nieuwe state toevoegen aan de DOM, aan de scorelijst in de ol
    scores.innerHTML = newState.innerHTML

    // Loading state weghalen
    // Nu kan je waarschijnlijk de Loading state vervangen door een Success state
    console.log("Loading state weghalen")
    formButton.classList.remove("loading")
    formButton.textContent = "Save score"

  })

</script>
```

</details>

<details>
  <summary>Voorbeeld Client-side javascript meerdere Like buttons op een pagina</summary>

```HTML

{% if liked %}
  <!-- Ideal state -->
  <form method="POST" action="/detail/{{ id }}/unlike" data-enhanced="formulier-{{ id }}">
    <button type="submit">Unlike</button>
  </form>
{% else %}
  <!-- Empty state -->
  <form method="POST" action="/detail/{{ id }}/like" data-enhanced="formulier-{{ id }}">
    <button type="submit">Like</button>
  </form>
{% endif %}

<script type="module">

  // Als er ergens op de pagina een formulier wordt gesubmit..
  // (We maken hier gebruik van Event Delegation)
  document.addEventListener('submit', async function(event) {

    // Hou in een variabele bij welk formulier dat was
    const form = event.target

    // Als dit formulier geen data-enhanced attribuut heeft, doe dan niks speciaals (laat het formulier normaal versturen)
    // Dit doen we, zodat we sommige formulieren op de pagina kunnen 'enhancen'
    // Door ze bijvoorbeeld data-enhanced="true" of data-enhanced="formulier-3" te geven.
    // Data attributen mag je zelf verzinnen: https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Solve_HTML_problems/Use_data_attributes
    if (!form.hasAttribute('data-enhanced')) {
      return
    }

    // Voorkom de standaard submit van de browser
    // Let op: hiermee overschrijven we de default Loading state van de browser...
    event.preventDefault()

    // Verzamel alle formuliervelden van het formulier
    let formData = new FormData(form)

    // En voeg eventueel de name en value van de submit button toe aan die data
    // https://developer.mozilla.org/en-US/docs/Web/API/SubmitEvent/submitter
    if (event.submitter) {
      formData.append(event.submitter.name, event.submitter.value)
    }

    // Doe een fetch naar de server, net als hoe de browser dit normaal zou doen
    // Gebruik daarvoor het action en method attribuut van het originele formulier
    // Inclusief alle formuliervelden
    const response = await fetch(form.action, {
      method: form.method,
      body: new URLSearchParams(formData)
    })

    // De server redirect op de normale manier, en geeft HTML terug
    // (De server weet niet eens dat deze fetch via client-side JavaScript gebeurde)
    const responseText = await response.text()

    // Normaal zou de browser die HTML parsen en weergeven, maar daar moeten we nu zelf iets mee
    // Parse de nieuwe HTML en maak onderwater een nieuw Document Object Model aan
    const parser = new DOMParser()
    const responseDOM = parser.parseFromString(responseText, 'text/html')

    // Zoek in de onderwater DOM de nieuwe UI state op
    // We gebruiken hiervoor het eerdere data-enhanced attribuut, zodat we weten waar we naar moeten zoeken
    // In de nieuwe HTML zoeken we bijvoorbeeld naar data-enhanced="true" of data-enhanced="formulier-3"
    // (Hierdoor kunnen we ook meerdere formulieren op dezelfde pagina gebruiken)
    const newState = responseDOM.querySelector('[data-enhanced="' + form.getAttribute('data-enhanced') + '"]')

    // Overschrijf ons formulier met de nieuwe HTML
    // Hier wil je waarschijnlijk de Loading state vervangen door een Success state
    form.outerHTML = newState.outerHTML

  })

</script>
```
</details>

## Wo 22 apr
### Layout Shift
[Uitleg over Layout shifting](https://github.com/fdnd-task/user-experience-enhanced-website/blob/main/docs/layout-shift.md)

"Layout Shifts worden vaak veroorzaakt door video's of afbeeldingen zonder bekende afmetingen, lettertypes die later inladen en anders renderen dan de fallback, dynamische content die client-side wordt geladen, of bijvoorbeeld advertenties die zichzelf groter of kleiner maken nadat de pagina al geladen is."

#### Cumulative Layout Shift
"De CLS score gaat over alle Layout Shifts die op een pagina voorkomen, ook na de initiële render."

<img width="300" alt="image" src="https://github.com/user-attachments/assets/12ac9158-0eb9-497d-bdb0-51858da60631" />

>_De drie Core Web Vitals_

Voor `<img>`-elementen is het op te lossen door een vaste `width` en `height` toe te voegen. 
```HTML
<img src="/foto" alt="image" width="500" height="300"/>
```
<img width="300" alt="shared image (7)" src="https://github.com/user-attachments/assets/f7dffae6-0c74-4c95-91a7-8155452c0ec3" />

### Perceived Performance
[Uitleg voor percieved performance](https://github.com/fdnd-task/user-experience-enhanced-website/blob/main/docs/perceived-performance.md)

>[!NOTE]
>Perceived Performance = ervoor zorgen dat de gebruiker het _gevoel_ heeft dat een website sneller laadt of reageert

Door bijvoobeeld: 
- Skeleton screens = een lege versie van de pagina, waarin de content zoal plaatjes en video's nog moet worden geladen
- Visual Time Response voor Interfaces = is de tijd die voorbij gaat voordat er iets gebeurt
  - Instant response <300ms
  - Normal Delay 300ms - 2s
  - System is thinking 2 - 5s / een loading state toevoegen
  - Do something extra >5s / duidelijk maken waarom iets zo lang duurt hoe lang het nog duurt
- Illusies en slimme animaties
  - Ease-out animaties / als de interface direct moet reageren, zoals voor button states en het menu
  - Ease-in animaties / tonen van informatie zoals prompt, modal, success states en error meldingen
  - Progress bar / als je een progress bar naar het einde toe laat versnellen, zal de gebruiker het gevoel krijgen dat iets sneller is geladen

***

## 🌸Ma 27 okt t/m Di 05 mei - Meivakantie🌸

***

## Do 07 mei
### 3 Sprint review opdrachtgever | Snappthis

**Persoonlijke feedback**
- Call out interactie alleen op de swap van like en tomaat, niet op add of deleten van de interactie
- Loading van interactie op zelfde plek als het aantal, alleen '...' op het nummer
- Optioneel: Actions beter uitlijnen

**Alle feedback**

<img width="300" alt="shared image (8)" src="https://github.com/user-attachments/assets/eff02319-f4d2-4255-b996-772828597757" />


## Vrij 08 mei
### Retrospect sprint 10
#### Evaluatie zelftest sprint 9


#### Vragenlijst / Zelftest
0pnt = 🫣 | Ik ben hier nog niet aan toe gekomen

1pnt = 😅 | Ik heb hiermee geëxperimenteerd, maar ik weet nog niet goed wat dit is

2pnt = 🤓 | Ik begrijp dit, maar ik kan het nog niet (helemaal) zelfstandig toepassen

3pnt = 🍦 | I got this

1. Ik begrijp het verschil tussen client-side JavaScript en server-side JavaScript en wanneer ik welke het handigst in kan zetten 😅

2. Ik heb een strategie voor server-side JavaScript debuggen, voor client-side JavaScript debuggen, en voor Liquid code debuggen 🤓
<br> - server-side JavaScript debuggen: `console.log()` in de terminal
<br> - client-side JavaScript debuggen: `console.log()` in de browser
<br> - Liquid code debuggen: `{{ variabel | json}}` in html
 
3. Ik kan GET en POST routes aanmaken en request parameters gebruiken 🤓
<br> - [Permalink naar server.js bestand voor GET route](https://github.com/SieuwkeSheta/user-experience-enhanced-website/blob/f05cbc9236004f5c4682d9e5f4c6f8980d67ae54/server-optimized.js#L25-L34)
<br> - [Permalink naar server.js bestand voor POST route](https://github.com/SieuwkeSheta/user-experience-enhanced-website/blob/f05cbc9236004f5c4682d9e5f4c6f8980d67ae54/server-optimized.js#L295-L301)
<br> - [Permalink naar server.js bestand voor request parameters](https://github.com/SieuwkeSheta/user-experience-enhanced-website/blob/f05cbc9236004f5c4682d9e5f4c6f8980d67ae54/server-optimized.js#L26-L29)

4. Ik kan server-side JSON data fetchen uit een REST API 🤓
<br> - [Permalink naar server.js bestand voor JSON data fetchen uit een REST API](https://github.com/SieuwkeSheta/user-experience-enhanced-website/blob/f05cbc9236004f5c4682d9e5f4c6f8980d67ae54/server-optimized.js#L29-L30) 

5. Ik kan data uit een REST API filteren, sorteren en zoeken via query parameters 🤓
<br> - [Permalink naar server.js bestand voor het filteren van query parameters](https://github.com/SieuwkeSheta/user-experience-enhanced-website/blob/f05cbc9236004f5c4682d9e5f4c6f8980d67ae54/server-optimized.js#L58-L59)

6. Ik snap wat de async en await keywords doen in JavaScript code 😅

7. Ik weet wat het doel is van een try/catch block en kan het gebruiken bij het parsen van JSON 😅

8. Ik kan met een client-side fetch een werkend formulier verrijken 😅

9. Ik kan multi-page en single-page view transitions inzetten en aanpassen 😅

10. Ik kan verschillende manieren van responsive images uitleggen en toepassen 😅
<br> - `<Picture>`-element gebruiken om meerdere image formats te gebruiken, waaronder webp en avif met het `[srcset]`-attribuut.
<br> - [Permalink naar `<picture`-element in liquid view](https://github.com/SieuwkeSheta/user-experience-enhanced-website/blob/f05cbc9236004f5c4682d9e5f4c6f8980d67ae54/views/one-snappmap.liquid#L51-L55)

11. Ik weet hoe ik de resultaten van een performance audit moet interpreteren en hoe ik performance problemen kan oplossen😅
<br> - [Link naar performance audit test deeltaak wiki](https://github.com/SieuwkeSheta/performance-audit/wiki/Performance-Audit-Test-%E2%80%90-Prins-Willem-Alexander-Manege)

12. Ik weet hoe ik met client-side JS de UX kan verbeteren, rekening houdend met progressive enhancement 😅
<br> - [Link naar issue met ontwerpen en bouwen van een client-side JS verbetering, rekening houdend met progressive enhancement](github.com/SieuwkeSheta/progressive-enhancement/issues/3)

13. Ik weet hoe ik binnen HTML, CSS en client-side JS nieuwe technieken toe kan passen, rekening houdend met oudere browsers 😅

14. Ik weet wat objecten, arrays, strings, loops, variabelen, functies en parameters zijn, en kan die in JavaScript inzetten 😅

15. Ik weet wat geavanceerdere concepten in JavaScript zijn, zoals closures, promises, callbacks, scope en de event loop 🫣

16. Ik kan via GitHub met feature branches werken, pull requests aanmaken, reviewen en mergen 🫣

17. Ik weet hoe ik formulieren pro-actief kan valideren met client-side code 🫣

18. Ik weet de eerste regel van ARIA, en wat dat betekent voor hoe ik HTML schrijf 🫣

19. Ik weet wat layout shifts zijn, door wat ze veroorzaakt worden, hoe ik ze kan meten en hoe ik ze kan oplossen 🤓
<br> - Layout shifts zijn verschuivingen in onderdelen op de website die kunnen verspringen als andere onderdelen worden ingeladen, voorbeeld van het voorkomen: door een `width` en `height` toe tevoegen aan een `<img>`-element.

20. Ik weet wat de Core Web Vitals zijn, hoe ik die kan meten, en hoe ik de cijfers moet interpreteren 😅

21. Ik weet hoe perceived performance invloed heeft op de beleving van een gebruiker, en ik heb de ontwerp- en code vaardigheden om die toe te passen 😅

22. Ik kan UI states in meerdere lagen van progressive enhancement inzetten om de UX te verbeteren 😅

23. Ik kan een UI leuker en prettiger maken, zonder de core functionaliteit uit het oog te verliezen 😅

24. Ik kan scroll-driven animations inzetten om de UI beter te maken 🫣

25. Ik weet hoe ik verschillende vormen van feature detection in kan zetten in HTML, in CSS en in client-side JS 😅
<br> - CSS: `@supports`
<br> - JS: `if (document) {
})
} else {`

Totaal aantal puntent: 25 punten
