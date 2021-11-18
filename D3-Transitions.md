Op dag 4 heb ik besloten om een soort van opnieuw te gaan beginnen, ik ben vandaag namelijk begonnen met de cursus waarin ik het volgende geleerd heb. 

### Loading external data
Dit kon ik natuurlijk door de 2 weken lang functional programming, toch was dit wel een beetje anders omdat je nu de d3 method kon gebruiken: 

```jsx
d3.json
```
Deze method maakt het mogelijk om json bestanden binnen te halen. 

### data Joins
data joins is een benaming voor het inladen van elementen afgestemd op de data die je binnen haalt, stel je hebt 5 stukken data en voor elke wil je een bar tonen dat moet je dus voor elke data een <rect> maken, maar hoe doe je dat?
```jsx
const rectangles = g.selectAll('rect')
        .data(data);

rectangles.enter().append('rect')
        .attr('y', (d, i) => y(0))
        .attr("height", 0)
        .attr('fill', staticColor)
```
1. Eerst zeg je ik wil dat de variabele rectangles alle 'rect' element selecteert en met de method .data(data) zeg ik dat ik voor elke data een rect wil aanmaken. 
2. Volgens ga ik de rectangles echt visueel maken door ze te joinen in mijn svg. Dit gebeurd door de .enter() method samen met de .append() method.

### Making an svg
Als je een svg wil maken moet je de <svg> tag gebruiken, hierbinnen maak je alle svg elementen. 
```jsx
const svg = d3.select('#chart-area').append('svg')
    .attr('width', width + margin.left + margin.right)
    .attr('height', width + margin.top + margin.bottom)
```