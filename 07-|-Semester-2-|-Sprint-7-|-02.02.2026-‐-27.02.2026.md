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

## Ma 16 feb
### User Generated Content
[Uitleg over 'User Generated Content'](https://github.com/fdnd-task/connect-your-tribe-squad-page/blob/main/docs/user-generated-content.md)

#### HTTP request

<ins>Standaard HTTP request:</ins>
<br>Een website doet een HTTP (HyperText Transfer Protocol) request naar een server voor een kattenplaatje. De server geeft een response met het betreffende plaatje, zodat de browser het kan laten zien:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/1c9edadf-1cab-4074-b12a-40062fc7c598" />

> _Julia Evans @Bork_

<ins>HTTP request via eigen NodeJS server en via Directus:</ins>
<br>Een website doet een HTTP (HyperText Transfer Protocol) request naar de eigen NodeJS server (die op Render staat), die server doet ook een HTTP request naar de Directus API. Directus geeft een response aan de NodeJS server, die server geeft een response aan de browser.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/e611e9ff-a5be-4b3b-aa87-d75c67dfdf3f" />

> _Eigen tekening_

#### GET vs POST
 `GET`: Elk adres dat je invoert in je browser, en elke link die je bezoekt met een `<a href="/een-url">`, zorgt voor een `GET` request. `GET` requests halen alleen gegevens op: `GET /something`. Formulieren gebruiken standaard ook een `GET` method.

`POST`: Bij het maken van een formulier kun je de method veranderen naar `method="POST"`, waarmee je aangeeft dat je iets naar de server gaat sturen. Je wilt nieuwe gegevens opslaan, een bericht toevoegen, een like uitdelen aan een recept, of een product toevoegen aan je wensenlijst.

> Als frontender heb je vooral te maken met POST requests als je formulieren ontwerpt en maakt. Bedenk hierbij dus dat eigenlijk alles wat iets verandert in een database een formulier nodig heeft. Ook als dat formulier niet als een standaard formulier met invoervelden is ontworpen. Denk hierbij aan “Add to cart” buttons, “Like” buttons, “Favorite” buttons, etc. Je houdt hier (in je breakdown) rekening mee als je een ontwerp omzet naar HTML.

[Oefenen met POST](https://github.com/fdnd-task/connect-your-tribe-squad-page/blob/main/docs/user-generated-content.md#oefenen-met-een-post)

<details>
<summary>Voorbeeld Oefening 2: een formulier met een POST én een server:</summary>

```JS
// Dit voeg je toe aan server.js

// 1. Maak een lege array aan
let messagesArray = []

// 2. Luister naar GET requests op /berichten
app.get('/berichten', async function (request, response) {
  // Render meteen de messages view, en geef de messages array mee
  response.render('messages.liquid', {
    messages: messagesArray
  })
})

// 3. Luister naar POST requests, ook op /berichten
app.post('/berichten', async function (request, response) {
  // Voeg de inhoud van het tekstveld toe aan de array
  messagesArray.push(request.body.message)
  // En stuur de browser terug naar /berichten, waar die een GET request uitvoert
  // De browser komt hierdoor dus weer “terug” bij 2, waardoor de view opnieuw gerenderd wordt
  response.redirect(303, '/berichten')
})
```
```Liquid
{# Dit staat in messages.liquid #}

{% for message in messages %}
   <p>{{ message }}</p>
{% endfor %}

<form method="POST" action="/berichten">
   <label>
     Nieuw bericht:
     <input type="text" name="message" required>
   </label>
   <button type="submit">Voeg toe!</button>
</form>
```
</details>

<details>
<summary>Voorbeeld Oefening 3: een formulier met een POST, én een server, én Directus:</summary>

In plaats van een simpele array aanmaken in onze server, lezen we dan `messages` uit Directus in:

```JS
// Dit voeg je toe aan server.js

app.get('/berichten', async function (request, response) {

  // Filter eerst de berichten die je wilt zien, net als bij personen
  // Deze database wordt gedeeld door iedereen, dus verzin zelf een handig filter,
  // bijvoorbeeld je teamnaam, je projectnaam, je person ID, de datum van vandaag, etc..
  const params = {
    'filter[for]': 'demo-16-februari',
  }
  
  // Maak hiermee de URL aan, zoals we dat ook in de browser deden
  const apiURL = 'https://fdnd.directus.app/items/messages?' + new URLSearchParams(params)
  
  // En haal de data op, via een GET request naar Directus
  const messagesResponse = await fetch(apiURL)
  
  // Zet de JSON daarvan om naar een object
  const messagesResponseJSON = await messagesResponse.json()
  
  // Die we vervolgens doorgeven aan onze view
  response.render('messages.liquid', {
    messages: messagesResponseJSON.data
  })

})
```

Het bewaren in Directus is iets ingewikkelder dan onze `messages.push()` uit de tweede oefening. We kunnen in onze database een `for`, `from` en `text` opslaan, en dat doen we als volgt:

```JS
// Dit voeg je toe aan server.js

app.post('/berichten', async function (request, response) {

  // Stuur een POST request naar de messages database
  // Een POST request bevat ook extra parameters, naast een URL
  await fetch('https://fdnd.directus.app/items/messages', {

    // Overschrijf de standaard GET method, want ook hier gaan we iets veranderen op de server
    method: 'POST',

    // Geef de body mee als JSON string
    body: JSON.stringify({
      // Dit is zodat we ons bericht straks weer terug kunnen vinden met ons filter
      for: 'demo-16-februari',
      // En dit is ons eerdere formulierveld
      text: request.body.message
    }),

    // En vergeet deze HTTP headers niet: hiermee vertellen we de server dat we JSON doorsturen
    // (In realistischere projecten zou je hier ook authentication headers of een sleutel meegeven)
    headers: {
      'Content-Type': 'application/json;charset=UTF-8'
    }

  })

})
```

De `messages.liquid` blijft hetzelfde.

```Liquid
{# Dit staat in messages.liquid #}

{% for message in messages %}
   <p>{{ message }}</p>
{% endfor %}

<form method="POST" action="/berichten">
   <label>
     Nieuw bericht:
     <input type="text" name="message" required>
   </label>
   <button type="submit">Voeg toe!</button>
</form>
```
</details>

## Di 17 feb

## Wo 18 feb
### Wrap-up
[Uitleg over de Wrap-up](https://github.com/fdnd-task/connect-your-tribe-squad-page/blob/main/docs/wrap-up.md#wrap-up)

#### Standup 
[Uitleg over een Standup](https://github.com/fdnd-task/connect-your-tribe-squad-page/blob/main/docs/wrap-up.md#standup)
De _Daily standup_ is een dagelijkse bijeenkomst van het Scrumteam van maximaal 15 minuten. Het doel van de daily standup meeting is om werkzaamheden op elkaar af te stemmen en een plan te hebben voor de komende 24 uur. De tijd en plaats van de daily standup meeting zijn altijd hetzelfde. In de _Daily standup_ los je problemen niet op, dat komt daarna!

<ins>Aanpak</ins>
1. Wat heb je aan het project gedaan sinds de vorige keer dat het team samenkwam?
2. Wat ga je doen?
3. Waar heb je hulp bij nodig of waar loop je vast?


### Workshop Advanced NodeJS | Create, Read, Update, Delete. | Justus

<img width="300" alt="image" src="https://github.com/user-attachments/assets/74888fc0-9e6a-4265-953d-9fc45d6cb93d" />

> [!NOTE]
> - GET = Ophalen van data
> - POST = Versturen van data
> - PATCH = Kleine stukjes data updaten
> - PUT = Veranderd hele data
> - DELETE = Verwijderd data ⚠️Gevaarlijk⚠️

## Do 19 feb

## Vrij 20 feb
### Retrospect sprint 7
#### Vragenlijst / Zelftest
0pnt = 🫣 | Ik ben hier nog niet aan toe gekomen

1pnt = 😅 | Ik heb hiermee geëxperimenteerd, maar ik weet nog niet goed wat dit is

2pnt = 🤓 | Ik begrijp dit, maar ik kan het nog niet (helemaal) zelfstandig toepassen

3pnt = 🥞 | I got this

1) Ik kan uitleggen wat NodeJS, Express en Liquid zijn, hoe die samenwerken, en hoe ik daarmee lokaal een server kan maken. 😅

2) Ik weet wat het doel van package.json is, heb met npm packages geïnstalleerd en weet hoe ik die gebruik in mijn server code. 🤓

3) Ik kan met commando’s in de terminal een NodeJS project starten en stoppen, en kan uitleggen wanneer herstarten nodig is. 🥞

4) Ik heb een strategie voor debuggen in NodeJS, en weet hoe ik console.log() in kan zetten en uit kan lezen op de server. 😅

5) Ik weet wat URLs zijn, en kan de verschillende onderdelen van een URL benoemen en gebruiken. 😅

6) Ik weet wat in Express routes en route parameters zijn, en ik kan zelf een nieuwe route aanmaken volgens mijn eigen URL ontwerp. 🤓

7) Ik weet wat de request en response argumenten zijn binnen een route callback functie in Express, en welke ik waarvoor kan gebruiken. 😅

8) Ik weet wat een query parameter is, hoe ik die kan gebruiken in server-side code, en hoe ik die via links en formulieren kan veranderen. 😅

9) Ik snap wat HTTP is, kan het verschil tussen GET en POST methods uitleggen, en snap dat mijn NodeJS code zowel server als client is. 🤓

10) Ik weet wat een REST API is, wat valide JSON data is en kan JSON data fetchen van verschillende API endpoints. 😅

11) Ik kan data uit een REST API filteren, sorteren of doorzoeken door query parameters aan te passen. 😅

12) Ik kan uitleggen wat Liquid doet, wat een view is, wat server-side rendering inhoudt en hoe ik data aan een view meegeef om dynamische HTML te renderen. 😅

13) Ik weet hoe ik in Liquid partials kan maken en gebruiken, en data mee kan geven aan partials. 🤓

14) Ik weet hoe ik verschillende Liquid filters toe kan passen en waar ik kan vinden hoe ze werken. 🤓

15) Ik heb een strategie voor het debuggen van dynamische data in Liquid views met het json filter. 😅

16) Ik weet wat control flow in Liquid is, en hoe ik if en for loops kan gebruiken in een Liquid view. 😅

17) Ik weet wat variabelen, objects, functions, keywords, arrays, strings, statements en expressions zijn in JavaScript. 😅

18) Ik snap wat de async en await keywords doen in JavaScript code, en wat die te maken hebben met promises. 🫣

19) Ik begrijp het verschil tussen client-side JS en server-side JS en kan uitleggen waarom JS in browsers onbetrouwbaarder is dan NodeJS. 😅

20) Ik kan gebruikers via een formulier data met een POST naar mijn server laten sturen, dit bewaren in een variabele en gebruiken in views. 😅

21) Ik kan naar de server gePOSTe formulier data bewaren in een REST API en weet die weer terug te vinden via een filter. 😅

22) Ik weet hoe ik Content First en mock data in kan zetten om snel een HTML prototype te maken met server-side code. 😅

23) Ik weet hoe ik verschillende UI states uit de UI stack kan verwerken in mijn views, en hoe ik daarin feedforward en feedback mix. 🫣

24) Ik weet dat ik niet weet hoeveel verschillende devices, operating systems, browsers, versies en varianten daarvan er in gebruik zijn en wat dat betekent voor testen. 😅

25) Ik weet wat Progressive Enhancement betekent, en ken minimaal vijf strategieën om dat toe te passen in mijn HTML, CSS en JS, waaronder feature detection. 🫣

Totaal aantal puntent: 29

