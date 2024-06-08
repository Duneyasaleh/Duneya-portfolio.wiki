Voor het bouwen van mijn portfolio heb ik gebruikgemaakt van SvelteKit. Deze keuze heb ik gemaakt omdat SvelteKit niet alleen gebruiksvriendelijk is, maar ook een uitstekende aanbeveling voor het ontwikkelen van snelle en responsieve websites.

Bij het ontwikkelen van mijn portfolio heb ik veel aandacht besteed aan het schrijven van nette en overzichtelijke code. Ik heb alles in componenten georganiseerd, wat niet alleen de structuur van de code verbeterde, maar ook het onderhoud en de foutopsporing aanzienlijk eenvoudiger maakte.

Door de componentgebaseerde aanpak kan ik snel en gemakkelijk specifieke delen van de website aanpassen of problemen opsporen. Dit draagt bij aan een efficiënter ontwikkelproces en zorgt ervoor dat de website consistent en betrouwbaar blijft werken.

Daarnaast heeft SvelteKit geholpen bij het optimaliseren van de prestaties van de website, waardoor bezoekers een soepele en snelle ervaring hebben. Dit is essentieel voor een portfolio, waar de eerste indruk vaak bepalend is.

## Github API 

Voor mijn portfolio heb ik een Svelte-component geschreven om mijn GitHub-gegevens dynamisch in te laden en weer te geven. Deze component maakt gebruik van de GitHub API om een lijst van mijn repositories op te halen, en stelt gebruikers in staat om door deze repositories te zoeken. Het schrijven van deze code was een uitdagend, maar leerzaam proces. Hier is een uitleg van hoe het werkt en de complexiteit ervan.

### Uitleg van de Code
**API URL Configuratie:**
De basis-URL voor de GitHub API en mijn gebruikersnaam zijn gedefinieerd als constante variabelen, samen met het pad naar mijn repositories. Deze worden gecombineerd om de volledige API URL te creëren.

```js
const GithubAPI = 'https://api.github.com/users';
const username = 'Duneyasaleh';
const RepoAPI = '/repos';
const ApiURL = `${GithubAPI}/${username}${RepoAPI}`;

```

**Data Ophalen met onMount:**
De onMount functie van Svelte wordt gebruikt om een fetch-verzoek te doen zodra de component is geladen. Dit verzoek haalt mijn repositories op van GitHub. De resultaten worden vervolgens gesorteerd op het aantal sterren (stargazers).

```js
onMount(async () => {
    try {
        const response = await fetch(ApiURL);
        repos = await response.json();
        
        repos.sort((a, b) => b.stargazers_count - a.stargazers_count);
    } catch (error) {
        console.error('Error fetching repos:', error);
    }
});

```

**Zoekfunctie:**
De search functie wordt gebruikt om de lijst van repositories te filteren op basis van de gebruikersinput. Dit gebeurt door de zichtbaarheid van de repository elementen te toggelen.

```js
function search() {
    const input = document.getElementById('searchInput');
    const filter = input.value.toUpperCase();
    const repoElements = document.querySelectorAll('.repository');

    repoElements.forEach((repoElement) => {
        const title = repoElement.querySelector('h2').innerText.toUpperCase();
        if (title.indexOf(filter) > -1) {
            repoElement.style.display = '';
        } else {
            repoElement.style.display = 'none';
        }
    });
}

```

**HTML en CSS:**
De HTML-structuur bevat een zoekveld en een container voor de repositories. De CSS zorgt voor een aantrekkelijke en gebruiksvriendelijke interface.

Complexiteit en Uitdagingen
Het integreren van de GitHub API en het dynamisch weergeven van de data was complex vanwege de asynchrone aard van API-verzoeken en de noodzaak om de data efficiënt te beheren en weer te geven. Het schrijven van nette en onderhoudbare code was essentieel om ervoor te zorgen dat de component goed functioneert en gemakkelijk aanpasbaar is.
