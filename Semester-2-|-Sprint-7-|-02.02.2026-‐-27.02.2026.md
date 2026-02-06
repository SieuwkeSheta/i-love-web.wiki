## Ma 2 feb
### Sprint planning en Visitekaartje met NodeJS
- [Uitleg sprint planning](https://github.com/fdnd-task/connect-your-tribe-profile-card/blob/main/docs/sprint-planning.md)
- [uitleg visitekaartje met NodeJS](https://github.com/fdnd-task/connect-your-tribe-profile-card/blob/main/docs/visitekaartje-met-nodejs.md)

> [!NOTE]
> NodeJS = server-side software waarmee je dynamische websites kunt maken
> 
> JSON = JavaScript Object Notation
>
> API = Application Programming Interface
>
> CMS = Content Management System
>
> Data fetchen = Data binnenhalen

### JSON
[Uitleg oefenen met JSON](https://github.com/fdnd-task/connect-your-tribe-profile-card/blob/main/docs/sprint-planning.md#oefenen-met-json)

JSON Object enkelvoud
```JSON
{
  "name": "sieuwke",
  "id": "276",
  "squad": "1j",
  "nickname": "CSS Sieuwke"
}
```

JSON Object _lijst (array)_ meervoud
```JSON
[ 
  {
    "name": "sieuwke",
    "id": "276",
    "squad": "1j",
    "nickname": "CSS Sieuwke"
  },
  {
    "name": "Iemand anders",
    "id": "234",
    "squad": "1j",
    "nickname": "Malle joopie"
  }
]
```

### Data fetchen
- [Uitleg oefenen met Data fetchen](https://github.com/fdnd-task/connect-your-tribe-profile-card/blob/main/docs/sprint-planning.md#data-fetchen)
- [FDND whois CMS (Content Management System)](https://whois.fdnd.nl/admin)

Dynamisch laden van data in de browser met de Console, van bijv: https://fdnd.nl/, via een JSON API:

```JS
personResponse = await fetch('https://fdnd.directus.app/items/person/276')
person = await personResponse.json()

console.log(person)
```

### Checkout - Mini quiz: NodeJS en Liquid
1. Hoe link je bestanden vanuit je _public_ map?
<br> _"Door een `/` vóór je link te zetten, bijv: `/style/style.css`."_

2. Wanneer moet je je server herstarten?
<br> _"Als je aanpassingen maakt in het `server.js` bestand."_

3. Wat moet je doen om je server te herstarten?
<br> _"Door in de terminal de toetscombinatie (`ctrl` + `c`) in te voeren, om de huidige taak te stoppen. En voor het herstarten in de terminal het commando `npm start` uit te voeren."_

4. Heb je _syntax highlighting_ voor _liquid_ code aan staan?
<br> _"`Shopify Liquid` met dank aan **Mohamed El Ibrahymy**, via Teams."_

5. Hoe open je de _terminal_ met je keyboard?
<br> _"Met de toetscombinatie (`ctrl` + ` )."_

6. Wat staat er in de _node_modules_ map?
<br> _"Packages gemaakt door vele honderde **open source** ontwikkelaars, die gratis gebruikt mogen worden."_

7. Welke _liquid_ filters heb je al gebruikt?
<br> _"{{ person.name }} om mijn naam uit de database te halen."_

## Di 3 feb

## Wo 4 feb
### Routes en Views
[Uitleg over Routes en Views](https://github.com/fdnd-task/connect-your-tribe-profile-card/blob/main/docs/INSTRUCTIONS.md#oefenen-met-routes-en-views)

> [!NOTE]
> - Routes zijn de stukjes achter de URL waar je site op draait.
> - Routes kun je koppelen aan Views, door een callback function. Elke keer dat een bezoeker een bepaalde route bezoekt, wordt de callback function uitgevoerd. In die functie wordt een view gerenderd.

Voor het maken van een nieuwe pagina:
1. Maak een nieuw leeg bestand aan in de map `views`, bijv: `practice.liquid`.
2. Maak een extra route aan voor de URL in `server.js`, bijv: `/oefenen`. Zorg dat `practice.liquid` gerenderd wordt als die URL bezocht wordt.

> Naam van de route hoeft _niet_ hetzelfde te zijn als de bestandsnaam

Voorbeeld:
```JS
app.get('/oefenen', async function (request, response) {
   // Render practice.liquid uit de Views map en geef de opgehaalde data mee, in een variabele genaamd person
   response.render('practice.liquid', {person: personResponseJSON.data})
})
```

### Liquid filters
- [Uitleg over Liquid filters](https://github.com/fdnd-task/connect-your-tribe-profile-card/blob/main/docs/INSTRUCTIONS.md#spelen-met-liquid-filters)
- [Lijst met Liquid filters](https://liquidjs.com/filters/overview.html)

> [!NOTE]
> - `{{ ... }}` - Place holders (Obejcts, Variables): om data op te halen
> - `{{ ... | ... }}` - Filters: om de opgehaalde data aan te passen
> - `{% ... %}` - Tags: om logica toe te voegen aan data bijv. voor datums

Voorbeeld:
```HTML
{{ article.published_at | date: '%a, %b %d, %y' }} => Fri, Jul 17, 15
```

### JSON.parse()
[Uitleg over JSON.parse() - @MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse)

> [!NOTE]
> JSON.parse() zorgt dat een string aan text gelezen kan worden in JS als JSON

Voorbeeld om custom data uit de database als string om te zetten in JSON, moet in het `server.js` bestand:
```JS
// Vul hier jouw eigen ID in (zie de instructies in de leertaak)
const personID = 276

// Doe een fetch naar een URL op de WHOIS API, ga pas verder als de fetch gelukt is
const personResponse = await fetch('https://fdnd.directus.app/items/person/' + personID)

// Lees van de response van die fetch het JSON object in, waar we iets mee kunnen doen
const personResponseJSON = await personResponse.json()

const personData = personResponseJSON.data
personData.custom = JSON.parse(personData.custom)
```

Voorbeeld om custom data uit de database te halen in Liquid:
```
{{ person.custom.residence }}
```
### Checkout - Mini quiz: Liquid, Routes en JSON.parse()
1. Hoe zou je Liquid beschrijven?
<br> Het is een taal die dynamische data kan ophalen uit een database.

2. Wat kun je met Liquid filters doen?
<br> Data ophalen uit de database.

3. Kun je Liquid code in de browser zien als je de HTML broncode bekijkt?
<br> Nee, de code veranderdt in een string met text.

4. Waar wordt Liquid code uitgevoerd?
<br> Op een server.

5. Waar wordt HTML uitgevoerd?
<br> In de browser.

6. Wat is een route?
<br> Stukjes achter de URL waar je site op draait.

7. Wat hebben routes met bestandsnamen te maken?
<br> Routes kun je koppelen aan bestandsnamen met een _callback functie_ Elke keer dat een bezoeker een bepaalde route bezoekt, wordt de callback function uitgevoerd. In die functie wordt een bestandsnaam gerenderd.

8. Kun je in je browser zien welke bestandsnamen je voor views hebt gebruikt? Kon dat vorig semester wel?
<br> Ja, bij de inspector mode onder het kopje 'Network'. Dat kon vorige semester niet, want toen hadden we onze content niet op een server draaien.

9. Wat doet JSON.parse()?
<br> Zorgt dat een string aan text gelezen kan worden in JS als JSON.

## Vrij 6 feb
### Bevindingen code uitleg server-side

- Je kunt routes aanmaken voor nieuwe pagina's
- Je kunt strings omzetten in bruikbare code, zoals `JSON.parse()`