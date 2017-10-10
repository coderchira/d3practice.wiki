### D3 Usage
##### Data
```js
//JS Array
var dataset = [3,5,10,15,25];
```
##### Data Joins
Data Joins is one of the core functionalities of D3.
```js
//select the svg element, 
//select the non existant circles elements,
//bind data -- sees 5 values in array, 0 circles, 
//          --so finally it means that we have a place to add 5-0 new circles
//enter method to create and select the new elements with bound data
//finally, create the circles with bound data
d3.select("svg")
.selectAll("circles")
.data(dataset)
.enter()
.append("circle");

//Dynamic sizing of the circles based on the particular object attribute
// Don't have to redraw the elements and referring the attribute is also easy
d3.select("circles")
.attr("r",function(d){
return d;
});
```
##### Scales
```js
//some representations may need to be scaled based on the data.
var scale = d3.scale().linear()
            .domain([100,1000])
            .range([0,500]);
scale(600) ; // outputs 250
```

##### Axis
```js
// creating axis using the values in the scale defined above
var axis = d3.svg.axis()
             .scale(scale);
svg.append("g")
   .call(axis);
```
##### Transition and Motion
##### Interactivity
##### Layout
##### Geomapping and Projections