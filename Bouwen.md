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


## Form

### Toelichting en Uitleg van Mijn GitHub Data-Laadcode in Mijn Portfolio

Voor het laden van mijn GitHub-data in mijn portfolio heb ik een vrij complexe code geschreven die gebruikmaakt van SvelteKit en GraphQL. Hieronder geef ik een gedetailleerde uitleg over de opzet en werking van deze code.

#### Import Statements
```javascript
import { fail } from '@sveltejs/kit';
import { GraphQLClient } from 'graphql-request';
import fetch from 'node-fetch';
```
Deze imports zijn essentieel voor het functioneren van de code. `fail` wordt gebruikt om foutmeldingen te retourneren, `GraphQLClient` wordt gebruikt om GraphQL-verzoeken te doen, en `fetch` wordt gebruikt om API-verzoeken te sturen.

#### Hygraph Client Initialisatie
```javascript
const hygraph = new GraphQLClient('https://api.hygraph.com/v2/your-endpoint', {
    headers: {
        authorization: `Bearer YOUR_HYGRAPH_API_TOKEN`
    }
});
```
Hier initialiseer ik een GraphQL-client voor Hygraph (voorheen GraphCMS). Dit stelt me in staat om gegevens op te halen van een specifieke endpoint met een autorisatie-token voor beveiligde toegang.

#### GraphQL Query
```javascript
const query = `
{
    posts {
        title
        content
    }
}
`;
```
Dit is een voorbeeld van een GraphQL-query die titels en inhoud van berichten ophaalt. Dit queryformulier maakt het gemakkelijk om gestructureerde gegevens uit mijn CMS te verkrijgen.

#### Load Functie
```javascript
export async function load() {
    try {
        const data = await hygraph.request(query);
        return {
            data
        };
    } catch (error) {
        console.error('Error fetching data from Hygraph:', error);
        return {
            error: 'Failed to fetch data'
        };
    }
}
```
De `load` functie is verantwoordelijk voor het ophalen van de data van Hygraph. Als er een fout optreedt, wordt deze netjes gelogd en wordt een foutmelding teruggestuurd.

#### Actions Object voor Formulierafhandeling
```javascript
export const actions = {
    default: async ({ request }) => {
        const formData = await request.formData();
        const name = formData.get('name');
        const email = formData.get('email');
        const message = formData.get('message');

        const validationResult = validateFormData(name, email, message);
        if (validationResult.error) {
            return fail(400, {
                error: validationResult.error,
                values: { name, email, message }
            });
        }

        const payload = preparePayload(name, email, message);

        try {
            const result = await sendApiRequest(payload);

            if (result.success) {
                return {
                    success: true,
                    message: 'Your message has been sent successfully!',
                    values: { name: '', email: '', message: '' }
                };
            } else {
                return fail(500, {
                    error: 'Something went wrong. Please try again!',
                    values: { name, email, message }
                });
            }
        } catch (err) {
            return fail(500, {
                error: 'Something went wrong. Please try again!',
                values: { name, email, message }
            });
        }
    }
};
```
Dit object bevat een `default` actie die formuliergegevens valideert en verwerkt. Na validatie wordt een payload gecreëerd en een API-verzoek verstuurd. Afhankelijk van het resultaat wordt een succes- of foutmelding teruggestuurd.

#### Validatie en Payload Voorbereiding
```javascript
function validateFormData(name, email, message) {
    if (!name || !email || !message) {
        return { error: 'Form incorrectly filled out!' };
    }
    return { error: null };
}

function preparePayload(name, email, message) {
    return {
        access_key: '70b08551-9494-4522-84c1-091057459db9',
        name: name,
        email: email,
        message: message
    };
}
```
Deze functies zorgen voor de validatie van de formuliergegevens en de voorbereiding van de payload die naar de API wordt gestuurd.

#### API Verzoek Functie
```javascript
async function sendApiRequest(payload) {
    const response = await fetch('https://api.web3forms.com/submit', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json'
        },
        body: JSON.stringify(payload)
    });

    const result = await response.json();

    return {
        success: response.ok,
        result
    };
}
```
Deze functie stuurt een API-verzoek naar Web3Forms en retourneert het resultaat van het verzoek. 

#### Svelte Script voor Formulierverbetering
```html
<script>
import { enhance } from '$app/forms';

let isSubmitting = false;
let successMessage = '';
let errorMessage = '';

function handleEnhance({ formElement }) {
    const handleSubmit = async ({ result }) => {
        isSubmitting = false;
        successMessage = '';
        errorMessage = '';

        if (result.type === 'failure') {
            errorMessage = result.data.error;
        } else if (result.type === 'success') {
            formElement.reset();
            successMessage = result.data.message;
        }
    };

    return handleSubmit;
}
</script>
```
In dit script gebruik ik `enhance` van SvelteKit om het formulierverzenden te verbeteren. Het script beheert de status van het formulier, inclusief het weergeven van succes- en foutmeldingen.

#### HTML Formulier
```html
<form
    method="POST"
    use:enhance={handleEnhance}
    on:submit={() => (isSubmitting = true)}
    class="contact-form"
>
    <input type="hidden" name="subject" value="You have received a new message from your form." />
    <input type="text" name="name" placeholder="Joe Burger" required />
    <input type="email" name="email" placeholder="joeburger@gmail.com" required />
    <input type="message" name="message" placeholder="Message" required />

    {#if successMessage}
        <p class="success-message">{successMessage}</p>
    {/if}

    {#if errorMessage}
        <p class="error-message">{errorMessage}</p>
    {/if}

    <button type="submit" class="submit-button" disabled={isSubmitting}>
        {#if isSubmitting}
            Sending...
        {:else}
            Send
        {/if}
    </button>
</form>
```
Dit HTML-formulier maakt gebruik van de `handleEnhance` functie voor formulierverbetering. Het formulier bevat velden voor naam, e-mail en bericht, en toont succes- of foutmeldingen op basis van de invoer en het resultaat van de verzending.

#### Conclusie
Het schrijven van deze code was een complexe maar leerzame ervaring. Het integreerde meerdere technologieën en technieken, waaronder SvelteKit, GraphQL, en API-verzoeken, om een naadloze en efficiënte gegevenslaad- en formulierverzendingsfunctionaliteit te bieden. Dit project heeft mijn vaardigheden in webontwikkeling versterkt en benadrukt het belang van gestructureerde en overzichtelijke code.
