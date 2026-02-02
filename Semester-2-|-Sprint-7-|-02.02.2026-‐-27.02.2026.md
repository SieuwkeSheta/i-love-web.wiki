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

### Mini quiz: NodeJS en Liquid
1. Hoe link je bestanden vanuit je _public_ map?
<br> _"Door een `/` vóór je link te zetten, bijv: `/style/style.css`."_

2. Wanneer moet je je server herstarten?
<br> _"Als je de huidige taak wil stoppen en controle wil terugkrijgen van het programma."_

3. Wat moet je doen om je server te herstarten?
<br> _"Door in de terminal de toetscombinatie (`ctrl` + `c`) in te voeren, om de huidige taak te stoppen. En voor het herstarten in de terminal het commando `npm start` uit te voeren."_

4. Heb je _syntax highlighting_ voor _liquid_ code aan staan?
<br> _"`Shopify Liquid` met dank aan **Mohamed El Ibrahymy**, via Teams."_

5. Hoe open je de _terminal_ met je keyboard?
<br> _"Met de toetscombinatie (`ctrl` + ` )."_

6. Wat staat er in de _node_modules_ map?
<br> _"Packages gemaakt door vele honderde **open source** ontwikkelaars, die gratis gebruikt mogen worden."_

7. Welke _liquid_ filters heb je al gebruikt?