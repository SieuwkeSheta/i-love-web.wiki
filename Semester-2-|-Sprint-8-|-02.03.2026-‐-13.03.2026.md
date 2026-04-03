## Ma 02 ma
### Sprint planning en Briefing/Debriefing
- [Uitleg sprintplanning](https://github.com/fdnd-task/server-side-rendering-server-side-website/blob/main/docs/sprint-planning.md#sprint-planning)


Voor de opdracht 'Server-side rendering Server-side website' heb ik opdrachtgever 'Snappthis'.
- [Issue Briefing/Debriefing](https://github.com/SieuwkeSheta/server-side-rendering-server-side-website/issues/1)

## Di 03 ma
### 13e CSS Challenge: Viewtransitions
[13e CSS Challenge, Viewtransitions, met oefeningen voor het leren en begrijpen van "Viewtransitions" in CSS](https://github.com/fdnd-task/css-challenges/blob/main/docs/challenge_view-transitions.md)

Aantekeningen:

<img width="300" src="https://github.com/user-attachments/assets/f8b2b730-e0eb-4286-be1f-a58efe75c3a2" alt="">

<img width="300" src="https://github.com/user-attachments/assets/ac5ea602-3aa6-4535-ac3c-9b044a061490" alt="">

<img width="300" src="https://github.com/user-attachments/assets/4a115c0b-93bb-44f8-bc31-64152a926d01" alt="">

<img width="300" src="https://github.com/user-attachments/assets/01e5767d-d271-4dca-8829-7be4f36dc8f9" alt="">


## Wo 04 ma
### Templating met JSON Data
- [Uitleg over het fetchen van data en dit gebruiken in Liquid om HTML te renderen](https://github.com/fdnd-task/server-side-rendering-server-side-website/blob/main/docs/templating-met-json.md#templating-met-json-data)
- [Uitleg over data analyseren uit directus](https://github.com/fdnd-task/server-side-rendering-server-side-website/blob/main/docs/templating-met-json.md#data-analyseren)

> Door `?fields=*` mee te geven, krijg je alle velden. Met een komma kan je meer velden laten zien, bijvoorbeeld door `?fields=*,persons.*` mee te geven, krijg je data van de gelinkte personen. 

### Checkout - Leg de termen voor de "JavaScript Object Notation" in eigen woorden uit

> [!NOTE] 
> Object = Een object zit tussen de `{` en `}`. 
```JSON
{
 "slug": "squad-1e",
 "name": "Squad 1E",
 "uuid": "217f68ac-44d3-4980-9914-9ef5f7649d8f",
 "users": [28, 29, 30, 31, 32, 33, 34, 35],
 "snappmap": [5]
}
```

> [!NOTE]
> Array = een lijst met meerdere objects onder elkaar.

```JSON
{
  "slug": "squad-1e",
  "name": "Squad 1E",
  "uuid": "217f68ac-44d3-4980-9914-9ef5f7649d8f",
  "users": [28, 29, 30, 31, 32, 33, 34, 35],
  "snappmap": [5]
},
{
  "slug": "squad-2e",
  "name": "Squad 2E",
  "uuid": "292c7046-9e83-461a-89eb-f75b612a7bec",
  "users": [2, 17, 18, 19, 20, 21, 22],
  "snappmap": [4]
},
```

> [!NOTE]
> Key =  Hoort bij een 'value', ze zijn gescheiden met een `:` en is het gedeelte "name" bij het voorbeeld:

```JSON
"name": "Squad 2E"
```

> [!NOTE]
> Value = Hoort bij een 'key', ze zijn gescheiden met een `:` en is het gedeelte "Squad 2E" bij het voorbeeld:

```JSON
"name": "Squad 2E"
```

>[!NOTE]
> String = Meerdere key/value paren bij elkaar.

```JSON
"slug": "squad-2e",
"name": "Squad 2E",
"uuid": "292c7046-9e83-461a-89eb-f75b612a7bec",
```

>[!NOTE]
> Number = Is een value zonder `""` en is het gedeelte '30' in het voorbeeld:

```JSON
"age": 30
```

>[!NOTE]
> Boolean = Is een value die `true` of `false` kan zijn.

```JSON
"sale": true
```

>[!NOTE]
> Null =  Een value met geen data er in.

```JSON
"sale": null
```

## Do 05 ma

## Vrij 06 ma
### We ❤️ Web - Robin van der Heijden - van [Q42](https://www.q42.nl/)

- `prefers reduced motion` --> alternatief kan een 'fade' zijn inplaats van de hele animatie uitzetten
- Toegankelijk wordt nog niet overal toegepast op de werkvloer, dus wij als FDND studenten hebben een voorsprong
- Gebruik je 'I love web' als een portfolio

***

## Ma 09 ma
### Routing, Request en Response
[Uitleg over Routing, Request en Response](https://github.com/fdnd-task/server-side-rendering-server-side-website/blob/main/docs/routing-request-response.md#routing-request-en-response)

<img width="500" alt="image" src="https://github.com/user-attachments/assets/a611c4fe-485e-4d03-aecf-a3c369b53c09" />

>_Bron: [What are the parts of an URL](https://web.dev/articles/url-parts#url_analyzer) - @web.dev_

Express Route Parameters

<img width="500" alt="image" src="https://github.com/user-attachments/assets/41bc68d1-7ea0-4fe6-9f4b-f702d5c44156" />

>_Bron: [Route paths based on regular expressions - @Express](https://expressjs.com/en/guide/routing.html#route-paths-based-on-regular-expressions)

Express Response Methods

<img width="500" alt="image" src="https://github.com/user-attachments/assets/af8c9acb-7176-449c-a89c-60911b026402" />

>_Bron: [Response methods - @Express](https://expressjs.com/en/guide/routing.html#response-methods)_

## di 10 ma

## Wo 11 ma
### Data filteren en sorteren met Directus - opdrachten
[Opdracht data filteren en sorteren met Directus](https://github.com/fdnd-task/server-side-rendering-server-side-website/blob/main/docs/data-filtering-en-template-filters.md#opdracht)

- Experiment 1: Ik wil alle studenten gesorteerd op `name`
<br> Directus API: `https://fdnd.directus.app/items/person/?sort=name`
<br> Uitleg: `?sort=name` sorteert alle namen op alfabetische volgorde.

- Experiment 2: Ik wil alle `names` van studenten die een `name` hebben die begint met de letter D
<br> Directus API: `https://fdnd.directus.app/items/person/?filter[name][_starts_with]=D`
<br> Uitleg: `?filter[name][_starts_with]=D` kijkt welke namen starten met de letter 'D'.

- Experiment 3: Ik wil alle `names` van studenten die een `name` hebben die begint met de letter D of K
<br> Directus API: `https://fdnd.directus.app/items/person/?filter[_or][1][name][_starts_with]=D&filter[_or][2][name][_starts_with]=K`
<br> Uitleg: `[_or][1]` en `[_or][2]` laten zien dat er meerdere keuzes zijn, er zouden ook meerdere `[_or][1]`'s bij elkaar gezet kunnen worden. Dan ziet de browser dat als 1 keuze.

- Experiment 4: Ik wil alle `names` en `birthdates` van studenten die een `birthdate` hebben ingevuld
<br> Directus API: `https://fdnd.directus.app/items/person/?fields=name,birthdate&filter[birthdate][_neq]=null`
<br> Uitleg: `filter[birthdate][_neq]=null` checkt of er niks is ingevuld bij de birthdate en dan laat die ze niet zien.

- Experiment 5: Ik wil alle `names` en `birthdates` van studenten met een `birthdate` in 2002
<br> Directus API: `https://fdnd.directus.app/items/person/?fields=name,birthdate&filter[year(birthdate)][_eq]=2002`
<br> Uitleg: `&filter[year(birthdate)]` haalt het jaar op uit de 'birthdate' en `[_eq]=2002` checkt of of het gelijk is aan '2002'

- Experiment 6: Haal een lijst van alle unieke fav_tag op, en laat zien hoeveel mensen die tag hebben
<br> Directus API: `https://fdnd.directus.app/items/person/?fields=fav_tag&groupBy=fav_tag&aggregate[count]=fav_tag`
<br> Uitleg: `&groupBy=fav_tag` groepeert de 'fav_tag's en `&aggregate[count]=fav_tag` telt alle personen met die gegroepeerde 'fav_tag'

## Do 12 ma
### 1e Sprint review opdrachtgever | Snappthis

**Persoonlijke feedback**

> Goed gebruik gemaakt van de manier waarop je data ophaalt door eerst de database te onderzoeken

**Algemene feedback/ nieuwe afspraken**

[Zelf gemaakt overzicht](https://github.com/user-attachments/files/26465652/1e.Sprintreview.Snappthis-12-03-2026-Algemene.feedback-afspraken.pdf)

<img width="300" alt="Image" src="https://github.com/user-attachments/assets/e4bdb109-3bb3-4998-bef6-64df8241840f" />

## Vrij 13 ma
