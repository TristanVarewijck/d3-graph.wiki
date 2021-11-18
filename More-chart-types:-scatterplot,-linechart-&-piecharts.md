Vandaag ben ik gewoon verder gegaan met de cursus ik heb vandaag geoefend met de verschillende manieren van het maken van de xAxis en de yAxis. 

Voor het maken van de xAxis van mijn barchart heb ik d3.scaleBand() gebruikt. Waarom? omdat scaleBand een speciale method is voor het maken van de xAxis voor een barchart. 

```jsx
const x = d3.scaleBand()
```

Na het declaren van je x Axis is het nu tijd om te bepalen wat er op je x Axis moet komen te staan. Dit heb ik als volgt gedaan: 

```jsx
 .domain(data.map(d => d.id))
 .range([0, width])
    .paddingOuter(0.3)
    .paddingInner(0.2);

```
Met de .domain geef je aan wat je op de xaxis wilt hebben staan hier staat dat ik voor elke data de id op de xaxis kwijt wil
Daarna zeg ik dat de range (scaling) een max width heeft van de volledig width van de svg. 

Bij het maken van de yAxis heb ik d3.linearScale() gebruikt. 

```jsx
const y = d3.scaleLinear()
```
Je gebruikt scaleLinear wanneer je getallen hebt die consistent oplopend zijn. 

```jsx
 y.domain([0, d3.max(data, d => d.data)
.range([height, 0]);
```
En ook hier geld hetzelfde voor de xAxis. 


Nu ik dit goed begrijp is het eigenlijk best logische en makkelijk :) 

