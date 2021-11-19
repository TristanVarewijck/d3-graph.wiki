Helaas was ik niet bij de feedback session, 

Ik heb maar besloten om verder te gaan met mijn project. 

Het doel van vandaag was om mijn project zo goed als af te maken, 

Ik wilde namelijk nog ander soort data checken en een interactie maken dit heb ik gedaan door 2 verschillende opties te tonen 1 voor de "market-cap" en 1 voor de "total-volume" 

Dit heb ik op deze manier gedaan: 

```jsx
// options to select from deciding wich data to show
const select = document.getElementById('filter');
let optionValue = !select.options[select.selectedIndex].value;
```
Ik heb eerst een simpel select gemaakt waarin twee opties zijn namelijk "false" of "true" 
Wanneer de value van de select veranderd sla ik deze waarde op in een variabel die later weer word doorgegeven. 

```jsx
function update(data) {
    const t = d3.transition().duration(500).ease(d3.easeLinear); // set a basic transition
    const value = optionValue ? 'market_cap' : 'total_volume' // else if - for showing the value of true or false
    x.domain(data.map(d => d.id)) // The xAxis should go from the first id name till the last
    y.domain([0, d3.max(data, d => d[value])])
```
Hier een voorbeeld: In de update function word bepaald welke value uit de dataset "telt"
In de y.domain zie je dat de yAxis word bepaald door de data uit d.value die dus verschillend kan zijn aan de hand van select. 