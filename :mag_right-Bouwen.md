Tijdens het bouwen heb ik verschillende dingen toegepast die ik heb geleerd tijdens de college's. Het ging vooral over het gebruik van data van de api en het maken van een loop. 

Hier een aantal voorbeelden:

Om de data te op te halen heb ik het volgende gedaan:

```js
const url = "https://whois.fdnd.nl/api/v1/squad/squad-a-2022";
```

```js
async function fetchJson(url) {
  return await fetch(url)
    .then((response) => response.json())
    .catch((error) => error);
}
```

Hier definieer ik naar de api en squad a, hiermee kan ik de data uit de api halen. 

```html 
    <div class="overview">
      <div class="cards">
        <% squad.members.forEach(member => { %>
        <a id="website" href="<%= member.website %>">
          <div class="card">
            <img
              class="card-img"
              src="<%= member.avatar %>"
              alt="Profiel foto van <%= member.name %>"
              onerror="this.onerror=null;this.src='/assets/fdnd.jpeg';"
            />
            <h2><%= member.name %> <%= member.prefix %> <%= member.surname %></h2>
            <h4><%= member.gitHubHandle %></h4>
            <p><%= member.id %></p>
          </div>
        </a>
        <% }) %>
      </div>
    </div>
```

Met het loopen van de data heb ik een kaartje gemaakt wat vervolgens voor elke member gebruikt wordt, heel gaaf dat ik dit geleerd heb in de afgelopen weken.