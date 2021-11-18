Op de eerste dag van frontend data hebben we een introductie gehad over D3.js en het gebruik van svgs. 

# SVG
Ik heb eerst gestoeid met svgs de syntax en hoe je die kan manipuleren met css animaties, dit was verrassend best lastig, omdat de syntax onbekend voor me was. 

```jsx
<div>
<!-- width = the box -->
<svg width="200" height="200">
 <ellipse height="100" width="100" cx="50" cy="50" rx="49" ry="49" 
          stroke="black" stroke-width="1"/>
</svg>
```
In de html heb ik een SVG tag met een aantal property's die de svg vormen: 
width, height bepaald de hoogte en de breedte 

In de svg tag heb ik ellipse tag die verschillende property's met zich mee neemt om een ellipse te vervormen. 
Door de cx en cy een totale waarde te geven van de de totale svg breedte en hoogte zorg ik ervoor dat de ellipse niet groter wordt dan de container er om heen. 

De rx en ry is de groote van de ellipse. door deze groote min de border-width te doen zorg ik ervoor dat hij in de container blijft. 

```jsx
ellipse:nth-of-type(1){  
  animation: hideshow 2s ease infinite;;  
  fill: green;
}



/*  keyframes */
@keyframes hideshow {
  0% { opacity: 1; }
  
  50% { cx: -300}
  
  100% { cx: 300; }
}
```
Met keyframes heb ik een kleine animatie gemaakt die ervoor zorgt dat de ellipse een beweging maakt in zijn eigen box.  


# D3
Na het spelen met de SVG heb ik onderzoek gedaan naar d3. 

Ik heb ten eerste gezocht naar grafieken die ik zou kunnen gebruiken voor mijn crypto app. Ik ben er achter gekomen dat d3 goed voldoet aan de grafieken die ik in gedachten heb dat zijn namelijk: 

[Line Chart, Missing Data](https://observablehq.com/@d3/line-with-missing-data) <br>
[Line Chart](https://observablehq.com/@d3/line-chart) <br> 
[Barchart](https://observablehq.com/@d3/bar-chart) 

Mijn doel voor deze week is om mijn data te kunnen koppelen aan een relatief simpele Barchart.. 
Ik denk dat dit wel mogelijk is, want heb ook aantal voorbeelden gevonden van andere mensen online die dit ook hebben gedaan en volgens mij is dit niet al te moeilijk als ik even goed ga bikkelen.  