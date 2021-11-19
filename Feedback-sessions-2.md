Nu ik echt bijna klaar ben wilde ik mijn grafiek nog wat mooier maken door Axis lijnen toe te voegen aan de bars en door de bar simpel weg te gaan stylen dit was niet heel moeilijk, voor het stylen van de bars heb ik simpel weg .attr("style", "fill")

Maar het maken van de lijnen was wel iets lastiger maar voorderest wel goed gelukt! 

Ik heb dit als volgt gedaan: 
```jsx
const yAxisCall = d3.axisLeft(y)
        .ticks(10)
        .tickSize(-width)
        .tickFormat(d => '€' +
            d + ',-')
    yAxisGroup.transition(t).call(yAxisCall)

    // ticks that show as lines from each value point
    d3.selectAll('g.tick')

        .select('line') //grab the tick line
        .style('stroke-width', 1)
        .style("stroke-dasharray", ("3, 3"))
```

Ik heb elke "tick" selecteerd en daarbinnen het "line" element, met de code daaronder heb ik de lijnen precies op de ticks weten te krijgen wat ik zelf wel een goeie toepassing vond voor mijn barchart