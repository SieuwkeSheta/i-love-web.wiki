## Di 01 sep
### Introductie Sveltekit

- [Introductie documentatie Sveltekit](https://svelte.dev/docs/kit/introduction)
- [SvelteKit interactive tutorial](https://svelte.dev/tutorial/kit/introducing-sveltekit)

#### Nieuwe pagina aanmaken

Elke `+page.svelte` maakt een nieuwe pagina aan. De losse `+page.svelte` in de `src/routes/` map is de voorpagina. 

<img width="150" alt="image" src="https://github.com/user-attachments/assets/92452d0d-47ca-4b83-bf5f-6bf844c0b548" />

*Screenshot van een src/routes/+page.svelte map*

Om een extra pagina aan te maken, voeg je een map toe aan de `src/routes/` map waarin je een `+page.svelte` zet. Dus dan krijg je bijvoorbeeld een `src/routes/about/+page.svelte`

<img width="150" alt="image" src="https://github.com/user-attachments/assets/cc8480a0-05ba-461e-905f-1ab63a93bef5" />

*Screenshot van een src/routes/about/+page.svelte map*

#### Component wat op elke pagina voorkomt

Om duplicatie van code te voorkomen, bijvoorbeeld voor een navigatiebalk, kun je `+layout.svelte` toevoegen aan de `src/routes/` map.

<img width="150" alt="image" src="https://github.com/user-attachments/assets/ea392fec-d5b5-4b32-8152-e0e29eb190b6" />

*Screenshot van een src/routes/+layout.svelte map*

Een `+layout.svelte`-bestand is van toepassing op elke onderliggende route, inclusief de bijbehorende `+page.svelte` (indien aanwezig).

De HTML in de volgende code is wat er op elke pagina wordt weergeven.

```JS
<script>
   let { children } =$props();
</script>

<nav>
   <a href="/">home</a>
   <a href="/about">about</a>
</nav>

{@render children()}
```

## Ma 07 sep
### Prioriteren 
- [Uitleg over prioriteren](https://github.com/fdnd-task/your-tribe-for-life-squad-page/wiki/Prioriteren)

#### Epics & User stories

Epics zijn grote stukken werk die kunnen worden opgesplitst in User stories, de User stories kunnen worden opgesplitst in Taken.

**Epic**
<br>Een Epic is een grote, overkoepelende taak of functionaliteit die te groot is om in één keer op te pakken.
>(bijv. "Gebruikers kunnen inloggen en hun profiel beheren")

**User story**
<br>Een User story is een korte en eenvoudige beschrijving van een softwarefunctie, geschreven vanuit het oogpunt van de eindgebruiker.
>_Template: Als [type gebruiker] wil ik [doel], zodat [reden]._

>(bijv. "Als ingelogde gebruiker wil ik mijn profielgegevens kunnen wijzigen, zodat ik mijn persoonlijke informatie kan updaten")

**Taken**
<br>Uit User stories kunnen taken worden afgeleid. Deze taken zijn specifieke acties die nodig zijn om de vereiste functionaliteiten te realiseren.

>bijv.:
> - Ontwerp en implementeer een "Bewerk profiel"-pagina.
> - Voeg een formulier toe om naam, e-mail en adres te wijzigen.
> - Zorg voor validatie van het formulier.
> - Implementeer back-end API om profielwijzigingen op te slaan.
> - Test de functionaliteit en de mobiele versie

#### Planning Poker
Planning poker is een tool om gezamelijk het werk op basis van complexiteit in inspanning in te schatten. Na het schrijven van de User stories ga je gezamenlijk in schatten hoeveel werk er in elke user story gaat zitten. 

<img width="400" alt="image" src="https://github.com/user-attachments/assets/19d59751-ed22-42c7-9362-456b3cd72093" />

>_Tekening van een voorbeeld van Planning poker - @[https://planningpoker.org](https://planningpoker.org/planning-poker-a-comprehensive-guide-to-agile-estimation/)_

#### MoSCoW Prioriteren
Met MoSCoW bepaal je welke user stories of taken belangrijker zijn dan andere:
- Must have
- Should have
- Could have
- Won’t have (this time)