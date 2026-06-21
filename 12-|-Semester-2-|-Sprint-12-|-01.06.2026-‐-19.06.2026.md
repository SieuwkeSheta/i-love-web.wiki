## Ma 01 juni
### Briefing/ debriefing Coding the Curbs

Voor de opdracht 'Proof of Concept' heb ik opdrachtgever 'Coding the Curbs'.
- [Google docs link voorbereiding briefing, debriefing en bewerkte debriefing](https://docs.google.com/document/d/1qOmETPOWGF76HkUXekVKfqQMtqsB7My6-_QMLrhiOhQ/edit?tab=t.0#heading=h.7j3ro3owmrau)

## Di 02 juni
### 16e CSS Challenge: Anchor positioning
[16e CSS Challenge, Anchor positioning, met oefeningen voor het leren en begrijpen van "Anchor positioning" in CSS](https://github.com/fdnd-task/css-challenges/blob/main/docs/challenge_anchor.md)

[Una's anchor postioning tool](https://chrome.dev/anchor-tool/)

<img width="400" alt="image" src="https://github.com/user-attachments/assets/3d64dc89-3a4a-43ce-ba29-86ce47ce9251" />

>_Voorbeeld van Una's website_

Code Voorbeelden:
```HTML
HTML

<section>
	<div>⚓️</div>
	<div>⛵️ happetee</div>
</section>
```

```CSS
CSS

/* HET ANKER */
div:nth-of-type(1) {
	width:2em;
	height:2em;
	
	anchor-name: --anker; /*custom naam */
	
}

/* DE BOOT */
div:nth-of-type(2) {
	width:fit-content;
	height:2em;
	
	
 	position: fixed; /* kan ook in 'absolute' */
	position-anchor: --anker;	/* plaats hier custom naam */
	position-area: block-start; /* positie vanaf target */
	margin: .5em;
	position-try-fallbacks: flip-block; /* als het anker niet past */
}

```

*** 

## Wo 10 juni
### 📱The web you want💻

<img width="300" alt="shared image (12)" src="https://github.com/user-attachments/assets/ac755aab-4e2d-464f-ba91-8dbeeff64874" />

<br>

<img width="300" alt="shared image (13)" src="https://github.com/user-attachments/assets/78554cda-8a2f-4f60-95f6-7a83b5a24944" />


## Vrij 12 juni
### We ❤️ Web - Laura van Olst en Marcel Zagwijn - [Bikkelhart](https://www.bikkelhart.com/)
- Synthetic User research = Geen echte gebruikers maar AI

Gebruik synthetic user research:
1. Persona aanmaken
2. Feedback vragen
3. Eventuele extra data aanleveren

[Synthetic user research opdracht in Teams](https://teams.microsoft.com/l/message/19:uPOnZx7Sopz7c1C-mYYD996Y7HnqPdMbixKMaByGNOs1@thread.tacv2/1781263742834?tenantId=0907bb1e-21fc-476f-8843-02d09ceb59a7&groupId=08453d9c-07da-4d65-927e-fe7917afafb5&parentMessageId=1781263742834&teamName=FDND%202526&channelName=General&createdTime=1781263742834)

## Vrij 19 juni
### Retrospect sprint 12
#### Evaluatie zelftest sprint 12


#### Vragenlijst / Zelftest
0pnt = 🫣 | Ik ben hier nog niet aan toe gekomen

1pnt = 😅 | Ik heb hiermee geëxperimenteerd, maar ik weet nog niet goed wat dit is

2pnt = 🤓 | Ik begrijp dit, maar ik kan het nog niet (helemaal) zelfstandig toepassen

3pnt = 🍦 | I got this

1. Ik begrijp het verschil tussen client-side JavaScript en server-side JavaScript en wanneer ik welke het handigst in kan zetten 🤓

2. Ik heb een strategie voor server-side JavaScript debuggen, voor client-side JavaScript debuggen, en voor Liquid code debuggen 🍦
<br> - server-side JavaScript debuggen: `console.log()` in de terminal
<br> - client-side JavaScript debuggen: `console.log()` in de browser
<br> - Liquid code debuggen: `{{ variabel | json}}` in html
 
3. Ik kan GET en POST routes aanmaken en request parameters gebruiken 🍦
<br> - [Permalink naar server.js bestand voor GET route](https://github.com/SieuwkeSheta/user-experience-enhanced-website/blob/f05cbc9236004f5c4682d9e5f4c6f8980d67ae54/server-optimized.js#L25-L34)
<br> - [Permalink naar server.js bestand voor POST route](https://github.com/SieuwkeSheta/user-experience-enhanced-website/blob/f05cbc9236004f5c4682d9e5f4c6f8980d67ae54/server-optimized.js#L295-L301)
<br> - [Permalink naar server.js bestand voor request parameters](https://github.com/SieuwkeSheta/user-experience-enhanced-website/blob/f05cbc9236004f5c4682d9e5f4c6f8980d67ae54/server-optimized.js#L26-L29)

4. Ik kan server-side JSON data fetchen uit een REST API 🍦
<br> - [Permalink naar server.js bestand voor JSON data fetchen uit een REST API](https://github.com/SieuwkeSheta/user-experience-enhanced-website/blob/f05cbc9236004f5c4682d9e5f4c6f8980d67ae54/server-optimized.js#L29-L30) 

5. Ik kan data uit een REST API filteren, sorteren en zoeken via query parameters 🍦
<br> - [Permalink naar server.js bestand voor het filteren van query parameters](https://github.com/SieuwkeSheta/user-experience-enhanced-website/blob/f05cbc9236004f5c4682d9e5f4c6f8980d67ae54/server-optimized.js#L58-L59)

6. Ik snap wat de async en await keywords doen in JavaScript code 🤓

7. Ik weet wat het doel is van een try/catch block en kan het gebruiken bij het parsen van JSON 🤓

8. Ik kan met een client-side fetch een werkend formulier verrijken 🤓

9. Ik kan multi-page en single-page view transitions inzetten en aanpassen 🤓

10. Ik kan verschillende manieren van responsive images uitleggen en toepassen 🤓
<br> - `<Picture>`-element gebruiken om meerdere image formats te gebruiken, waaronder webp en avif met het `[srcset]`-attribuut.
<br> - [Permalink naar `<picture`-element in liquid view](https://github.com/SieuwkeSheta/user-experience-enhanced-website/blob/f05cbc9236004f5c4682d9e5f4c6f8980d67ae54/views/one-snappmap.liquid#L51-L55)

11. Ik weet hoe ik de resultaten van een performance audit moet interpreteren en hoe ik performance problemen kan oplossen🤓
<br> - [Link naar performance audit test deeltaak wiki](https://github.com/SieuwkeSheta/performance-audit/wiki/Performance-Audit-Test-%E2%80%90-Prins-Willem-Alexander-Manege)

12. Ik weet hoe ik met client-side JS de UX kan verbeteren, rekening houdend met progressive enhancement 🤓
<br> - [Link naar issue met ontwerpen en bouwen van een client-side JS verbetering, rekening houdend met progressive enhancement](github.com/SieuwkeSheta/progressive-enhancement/issues/3)

13. Ik weet hoe ik binnen HTML, CSS en client-side JS nieuwe technieken toe kan passen, rekening houdend met oudere browsers 🤓

14. Ik weet wat objecten, arrays, strings, loops, variabelen, functies en parameters zijn, en kan die in JavaScript inzetten 🤓

15. Ik weet wat geavanceerdere concepten in JavaScript zijn, zoals closures, promises, callbacks, scope en de event loop 🫣

16. Ik kan via GitHub met feature branches werken, pull requests aanmaken, reviewen en mergen 🤓

17. Ik weet hoe ik formulieren pro-actief kan valideren met client-side code 😅

18. Ik weet de eerste regel van ARIA, en wat dat betekent voor hoe ik HTML schrijf 🍦

19. Ik weet wat layout shifts zijn, door wat ze veroorzaakt worden, hoe ik ze kan meten en hoe ik ze kan oplossen 🤓
<br> - Layout shifts zijn verschuivingen in onderdelen op de website die kunnen verspringen als andere onderdelen worden ingeladen, voorbeeld van het voorkomen: door een `width` en `height` toe tevoegen aan een `<img>`-element.

20. Ik weet wat de Core Web Vitals zijn, hoe ik die kan meten, en hoe ik de cijfers moet interpreteren 🤓

21. Ik weet hoe perceived performance invloed heeft op de beleving van een gebruiker, en ik heb de ontwerp- en code vaardigheden om die toe te passen 🤓

22. Ik kan UI states in meerdere lagen van progressive enhancement inzetten om de UX te verbeteren 🤓

23. Ik kan een UI leuker en prettiger maken, zonder de core functionaliteit uit het oog te verliezen 🤓

24. Ik kan scroll-driven animations inzetten om de UI beter te maken 😅

25. Ik weet hoe ik verschillende vormen van feature detection in kan zetten in HTML, in CSS en in client-side JS 🤓
<br> - CSS: `@supports`
<br> - JS: `if (document) {
})
} else {`

Totaal aantal puntent: 51 punten