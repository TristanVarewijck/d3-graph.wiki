In het weekend heb ik heel veel progressie gemaakt ik wil daarom vandaag laten zien wat ik gedaan heb en wat ik nog meer wil doen. 

### mouseover 
```jsx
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
```
Wat me een coole functie leek was een mousover die samenvattingende data liet zien wanneer je over de bars hoverd. 
Ik heb dit gedaan door de .on method aan de rects toe te voegen, wanneer je muis er overheen hovert laat hij de data zien als je muis weer verdwijnt gaan de data weg. :) 

### Labels
Ook heb ik de x en y labels gemaakt die aangeven waarde grafiek over gaat. 

```jsx
g.append('text')
    .attr('class', 'label x axis')
    .attr('transform', `translate(${width}, ${height + 125})`)
    .attr('text-anchor', 'end')
    .attr('font-size', '20px')
    // .attr('font-family', 'sans-serif')
    .text("Bluezilla Projects")
```
Door een svg element te maken en die te translaten op de juiste plek heb ik een x axis label. De y-label heb ik op de zelfde manier gedaan.