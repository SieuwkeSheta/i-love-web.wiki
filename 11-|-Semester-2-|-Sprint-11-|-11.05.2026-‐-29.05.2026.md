## Di 12 mei
### 14e CSS Challenge: Stuck, Snapped, Scrollable, Scrolled (en carousels) 
[15e CSS Challenge, Scroll states, met oefeningen voor het leren en begrijpen van "Scroll states" in CSS](https://github.com/fdnd-task/css-challenges/blob/main/docs/challenge_scroll-state.md)

<img width="300" alt="shared image (9)" src="https://github.com/user-attachments/assets/f989c5b8-9749-4fba-ae99-dfc2738a3dda" />

<br>

<img width="300" alt="shared image (10)" src="https://github.com/user-attachments/assets/9e257c33-cced-4d9a-8753-6c7bc9b8582e" />

## Wo 13 mei
### Feature branches & Pull requests
[Uitleg over Feature branches en Pull requests](https://github.com/fdnd-task/pleasurable-ui/blob/main/docs/feature-branches-en-pull-requests.md)

<img width="300" alt="shared image (11)" src="https://github.com/user-attachments/assets/84c992e3-276e-47e0-8bc3-02a16b534417" />


**Branches**
<br>"Met een _Branch_ maak je een afsplitsing van de _main_, je kopieert alles mee, maar zolang je op de afgesplitste _branch_ werkt, zie je jouw commits ook alleen maar op die _branch_"

**Pull request**
<br>"Om jouw _branch_ weer samen te voegen naar _main_ doe je een Pull _Request_. Met een _pull request_ vraag je of iemand anders jouw aanpassing wil checken en toe wil voegen aan de _main branch_"

>[!NOTE]
>Als je een Pull Request klaarzet, schrijf je instructies voor de reviewers. Schrijf wat jouw _branch_ doet, wat het is, wat je al getest hebt, en wat je van de reviewer verwacht.

**Merge**
<br>"Bij een _merge_ voeg je twee _branches_ samen, zodat je verder kunt werken op één punt."

#### Github workflows
**Centralized workflow**
<br>Met je team werk je op 1 repository en push je wijzigen direct naar het originele project.

<img width="200" alt="image" src="https://github.com/user-attachments/assets/a8563124-32f7-485c-b76d-31c946b2218a" />


<br>**Feature branch workflow**
<br>Teamleden maken per feature een branch en mergen deze met een Pull Request naar GitHub. Je kunt hierdoor aan verschillende features (issues) tegelijk werken, in verschillende branches.

<img width="200" alt="image" src="https://github.com/user-attachments/assets/7554f75a-8548-48dd-a1e7-c35a7841fa76" />

<br>**Forking workflow**
<br>Contributors forken de repository, maken wijzigingen in branches op hun eigen fork en met een pull request gaan de wijzigingen naar het originele project. In open source-projecten wordt vaak gewerkt met de _forking workflow_.

<img width="200" alt="image" src="https://github.com/user-attachments/assets/5c96f0e6-b20c-4ba0-8a0b-298587d0e939" />

***

## Ma 18 mei
### Pleasurable User Interface
[Uitleg over een Pleasurable User Interface](https://github.com/fdnd-task/pleasurable-ui/blob/main/docs/pleasurable-is-in-the-details.md)

#### Hierarchy of User Needs*

<img width="300" alt="image" src="https://github.com/user-attachments/assets/9f1221ef-aee0-4f26-adb7-bc4e39518f90" />

**Functional & Reliable**
- Bouw de functionaliteit robuust, met de simpelste techniek (HTML, Server-Side Rendering en URL design)
- Voeg Baseline CSS voor de huisstijl toe

**Usable**
"In de Usable laag zorg je ervoor dat je website goed te gebruiken is."
- Duidelijke visuele hiërarchie
- Gestalt principes
- Feedback en feedforward

**Pleasurable**
- Animaties en/of grappige feedback

## Wo 20 mei
### View Transitions
[Uitleg over view-transitions met JS](https://github.com/fdnd-task/pleasurable-ui/blob/main/docs/client-side-scripting-for-ux.md#view-transitions)

**Voorbeeld code navigatie verschillende pagina's in CSS**
```CSS
@view-transition {
    navigation: auto;
}
```

**Voorbeeld code navigatie dezelfde pagina met JS**

```HTML
<!doctype html>
<title>View Transitions</title>
<style>
button {
    view-transition-name: --knopje;
    background: #008C45;
    color: #fff;
    &.gekocht {
        font-size: 2em;
        background: #CD212A;
        position: fixed;
        right: 3em;
        bottom: 3em;
        scale: 1.5;
    }
    
    ::view-transition-group(--knopje) {
        animation-duration: 1s;
        animation-timing-function: ease-out;
    }
}
</style>

<script type="module">
const btn = document.querySelector('button');
btn.addEventListener('click', function() {
    if (document.startViewTransition) {
        document.startViewTransition(function() {
            btn.textContent = 'Gekocht!'
            btn.classList.add('gekocht');
        });
    } else {
        btn.textContent = 'Gekocht!'
        btn.classList.add('gekocht');
    }
});
</script>

<button>Koop een pizza!</button>
```

## Vrij 22 mei
### We ❤️ Web - [Joes Koppers](https://use.media/) - Creative technologie
- Het scherm heeft eindeloze mogelijkheden in tegenstelling tot het grafisch ontwerp van vroeger --> ivm bewegen op een scherm, het hoeft niet stgatisch.


