[Reference](https://www.youtube.com/watch?v=b9s7B7HYXhc&list=PLI_sHchSmdCCRq86X778ZpIlbOPCUF0MF)

### What is D3.JS?
It is a data-visualization JS library that enables you to create simple charts as well as complex network diagrams to represent data visually. Data-driven-documents where data is provided by the user and the document refers to the web based document comprising anything that can be rendered by the browser such as HTML or SVG.

###### D3 helps in doing the following 4 things:
1. Loading data
2. Binding data to web elements, creating new elements
3. Transforming elements(this is the stage at which mapping happens) based on the assigned data and setting visual properties accordingly
4. Transitioning elements based on user input

###### Following are things that D3 is not suited for
1. Not suited for exploratory data(from which some meaningful patterns can be discovered) visualization. For that, tools such has tableau and ggplot2 may help. D3 is best suited for explanatory data - such data which has already been discovered.This is constrained but focused where only important points are communicated.
2. Doesn't support old browsers.
3. Doesn't work with bitmap tiles as provided by google maps. But works well with vectors - SVG or geoJSON data.
4. Data needs to be shared at the client side as the d3 code will be executed on the client web browser and not the web server. So, if you don;t want to share data , you may not use D3.
### How is it different from other Data-visualization libraries?
<table>
<tr><td>Others</td><td>D3</td></tr>
<tr><td>Short learning curve</td><td>Steeper learning curve</td></tr>
<tr><td>Less customization</td><td>More customization available</td></tr>
<tr><td>Limited capability</td><td>Extensive charts to pick from</td></tr>
<tr><td>Limited applications created using Flash or JavaApplet</td><td>Used to create RIA;Works very well with Web standards technologies such as HTML5,CSS3,JS,SVG and DOM</td></tr>
<tr><td>Limitations as many of the chart's capabilities are encapsulated.</td><td>Flexibility; In D3.JS, developer has to only worry about the data and how the data needs to be represented is completely flexible.</td></tr>
</table>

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