Vandaag heb ik besloten om mij te verdiepen in de "update pattern" en ik moet zeggen dat dit aardig gelukt is. 

Over het update pattern <br> 

Bij het update pattern is het de bedoeling dat je een update() functie hebt waarin de elementen staan die moeten worden opgedate of aangeroepen worden telkens wanneer de data veranderd. 

De layout van dit pattern zit als volgt in elkaar:
Bij het update pattern is het de bedoeling om je code op te splitsen in
- Join de data with old / standard elements 
- Exit old elements not present in new data
- Enter new elements present in new data
- Update old elements present in new data

In mijn project heb ik het update pattern als volgt gebruikt: 
```jsx
// update function contains all elements/pieces that should be updated 
function update(data) {
    const t = d3.transition().duration(500).ease(d3.easeLinear); // set a basic transition
    const value = optionValue ? 'market_cap' : 'total_volume' // else if - for showing the value of true or false
    x.domain(data.map(d => d.id)) // The xAxis should go from the first id name till the last
    y.domain([0, d3.max(data, d => d[value])]) // The yAxis should go form 0 till the max value in the dataset


    // the Axis call where the xAxisgroup, scale, and transition are being called
    const xAxisCall = d3.axisBottom(x)
    xAxisGroup.transition(t).call(xAxisCall)

    // the Axis call where the yAxisgroup, scale, and transition are being called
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

    //  JOIN new data with old / standard elements
    const rectangles = g.selectAll('rect')
        .data(data);

    //  EXIT old elements not present in new data
    rectangles.exit().remove()

    //  ENTER new elements present in new data
    rectangles.enter().append('rect')
        .attr('y', (d, i) => y(0))
        .attr("height", 0)
        .attr('fill', staticColor)
        .on('mouseover', function (d, i) { // tooltip on mousover with additional data attacheted in the update function
            tooltip
                .html(
                    `<div>Month: ${d.id}</div><div>Market Cap: ${d.market_cap}</div><div>Total Volume: ${d.total_volume}</div>`
                )
                .style('visibility', 'visible');
            d3.select(this).transition().attr('fill', hoverColor);
        })

        .on('mousemove', function () {
            tooltip
                .style('top', d3.event.pageY - 10 + 'px')
                .style('left', d3.event.pageX + 10 + 'px');
        })
        .on('mouseout', function () {
            tooltip.html(``).style('visibility', 'hidden');
            d3.select(this).transition().attr('fill', staticColor);
        })
        //  UPDATE old elements present in new data 
        .merge(rectangles) // old elements that get updated with a transition
        .transition(t)
        .attr('rx', 2)
        .attr('x', (d, i) => x(d.id))
        .attr('y', (d, i) => y(d[value]))
        .attr('width', x.bandwidth)
        .attr("height", d => height - y(d[value]))

    rectangles.enter().append('image') // image for each value on the xAxis
        .attr('xlink:href', (d, i) => d.image)
        .attr("width", x.bandwidth())
        .attr('x', (d, i) => x(d.id))
        .attr('y', height + margin.top + 20)

        .attr("preserveAspectRatio", "none");

    const text = optionValue ? "marketCap ($)" : "volume ($)"
    yLabel.text(text)

}
```

Doormiddel van comments heb ik me code structuur gegeven en kan je goed zien hoe het update pattern te werking gaat. 

Wat gebeurt hier? 
1. Eerst worden de rectangles gemaakt die matchen aan de hoeveelheid data (niet visueel) 
2. Vervolgens worden de rectangles verwijderd die niet meer matchen aan data
3. Volgens worden de nieuwe rectangles daadwerkelijk gemaakt enter()
4. Als laatst worden de oude rectangles overschreven met de juiste data
