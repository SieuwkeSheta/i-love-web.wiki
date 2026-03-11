## Ma 02 ma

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

- Experiment 6: Haal een lijst van alle unieke fav_tag op, en laat zien hoeveel mensen die tag hebben