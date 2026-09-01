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
