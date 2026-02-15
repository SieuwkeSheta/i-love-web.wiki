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

### Code/ Design Review Node.JS Visitekaartje
[Uitleg over de Code/Design review van Node.JS voor het visitekaartje](https://github.com/fdnd-task/connect-your-tribe-profile-card/blob/main/docs/code-design-review-nodejs.md)

Feedback gegeven aan medestudenten:
- [Feedback voor Maarten](https://github.com/MaartentePoele/connect-your-tribe-profile-card/issues/1#issuecomment-3859331097)
- [Feedback voor Mathijs](https://github.com/MathijsN/connect-your-tribe-profile-card/issues/1#issuecomment-3859670144)
- [Feedback voor Julian](https://github.com/JulianDavelaar/connect-your-tribe-profile-card/issues/1#issuecomment-3864780171)

Feedback gekregen van medestudenten:
- [Feedback van Maarten](https://github.com/SieuwkeSheta/connect-your-tribe-profile-card/issues/2#issuecomment-3859344714)
- Feedback van Mathijs: [1](https://github.com/SieuwkeSheta/connect-your-tribe-profile-card/issues/2#issuecomment-3859771705), [2](https://github.com/SieuwkeSheta/connect-your-tribe-profile-card/issues/2#issuecomment-3859795062) en [3](https://github.com/SieuwkeSheta/connect-your-tribe-profile-card/issues/2#issuecomment-3859827898)

***

## Ma 9 feb
### Sorteren in de Database
[Uitleg over sorteren in de database](https://github.com/fdnd-task/connect-your-tribe-squad-page/blob/main/docs/squad-page-ontwerpen.md#sorteren)

>[!NOTE]
> Query parameter = een stuk informatie dat wordt toegevoegd aan de URL van een pagina om extra informatie te geven aan de server die de pagina laad
> 
>Syntax (`https://voorbeeld.nl/pagina?zoekterm=laptop&sorteer=prijs`):
> - **?**: Start de query-string.
> - **Key=Value**: De parameter, zoals categorie=schoenen.
> - **&**: Scheidt meerdere parameters van elkaar.
>

- [Lijst met _query parameters_ in Directus](https://directus.io/docs/guides/connect/query-parameters)
- [Lijst met filter regels in Directus](https://directus.io/docs/guides/connect/filter-rules)
- [Lijst met _Liquid Markup_](https://docs.modyo.com/en/platform/channels/liquid-markup.html)

## Di 10 feb
### 12e CSS Challenge: Container queries en units
[12e CSS Challenge, Container queries en units, met oefeningen voor het leren en begrijpen van "Container queries en units" in CSS](https://github.com/fdnd-task/css-challenges/blob/main/docs/challenge_containers.md)

## Wo 11 feb
### Filteren en Sorteren met Node.JS, JSON en de API
[Uitleg over het filteren en sorteren met Node.JS, JSON en de API](https://github.com/fdnd-task/connect-your-tribe-squad-page/blob/main/docs/filteren-en-sorteren.md)

[If...Else statements in JS](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/if...else)
[If...Else statements in Liquid](https://liquidjs.com/tags/for.html)

>[!NOTE]
> Server-side rendering = opgehaalde data wordt als variabele meegegeven aan de Liquid view. Hiermee wordt de code in jouw Liquid view uitgevoerd en als volledige HTML in de _response_ teruggegeven aan de browser.
>
>`response.render('index.liquid', {persons: personResponseJSON.data, squads: squadResponseJSON.data})`
>

Voorbeeld van een _for loop_:
```LIQUID
{% for person in persons %}
  <article>
    <h2>{{ person.name }}</h2>
    <p>{{ person.bio }}</p>
  </article>
{% endfor %}
```
Liquid wandelt automatisch door alle personen heen, en herhaalt voor élke persoon de HTML die je in de loop zet. _For loops_ werken voor _arrays_.

### Checkout - Vragen beantwoorden
1. Wat is een _query paramter_?
<br> Een stuk informatie dat wordt toegevoegd aan de URL van een pagina om extra informatie te geven aan de server die de pagina laad.

2. Op wat voor soort data kun je _for loops_ gebruiken?
<br> Ze werken voor _arrays_, dus een lijst met data. 

3. Welke Liquid tags ken je inmiddels?
<br> `{% if %}`, `{%  endif %}`, `{% for %}`, `{% endfor %}`, `{% else %}` en `{% elsif %}`

4. Welke Liquid filters heb je al gebruikt?
<br> `{{ personDetail.birthdate |  date: '%B %d%q, %Y'}}` voor het aanpassen van de manier hoe de geboorte datum wordt laten zien. 

5. Wat versta jij onder URL design, en nette URLs?
<br> Een korte, overzichtelijke en duidelijk URL adres. Voorbeeld: `example.com/running-shoes`

6. Wat vind je lelijke URLs?
<br> Voorbeeld: `example.com/?id=123&sort=desc` 

## Vrij 12 feb
### Code/ Design Review individuele Squad Page
[Uitleg over de code/design review van de individuele Squad Page](https://github.com/fdnd-task/connect-your-tribe-squad-page/blob/main/docs/code-design-review-design-squadpage.md)

Feedback gegeven aan medestudenten, met Jasin:
- [Feedback aan Mathijs](https://github.com/MathijsN/connect-your-tribe-squad-page/issues/5)
- [Feedback aan Heba](https://github.com/hebaahx/connect-your-tribe-squad-page/issues/3)

Feedback gekregen van medestudenten:
- Feedback van Mathijs en Heba: [1](https://github.com/SieuwkeSheta/connect-your-tribe-squad-page/issues/8), [2](https://github.com/SieuwkeSheta/connect-your-tribe-squad-page/issues/9) en [3](https://github.com/SieuwkeSheta/connect-your-tribe-squad-page/issues/10)

### We ❤️ Web - Susan Lau - van [campspace](https://campspace.com/nl)
<img width="500" alt="user-story" src="https://github.com/user-attachments/assets/8ec6586d-560d-4031-8d97-7ad6c882b78c" />

***



