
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

### History of web browsers and how it helped D3 to come into existance
In 1996, the introduction of JS in web browsers by Netscape,brought a significant change in browsing - for browsers to do more than just enable clicks on static pages. It was due to JS, that D3 exists today.
Visualization tools such as prefuse and flare were created by Jeff Heer and co-developers in 2006 and in 2009 respectively, but their limitation was that they needed browser plug-ins. So, there was a huge potential to be tapped by a visualization tool to work directly with the browsers without the need of a plug-in - this became more possible with the developments in web browsers.
By 2009, Jeff alongside Mike Bostock- his student at Stanford created Protovis, which simplified the process of creating data visualizations but still had some abstraction layer and was a difficult to debug and understand.
Then came D3 finally in 2011, announced by Jeff, Mike and Vadim O; which worked directly on the web document.
### How is it different from other Data-visualization libraries?
<table>
<tr><td>Others</td><td>D3</td></tr>
<tr><td>Short learning curve</td><td>Steeper learning curve</td></tr>
<tr><td>Less customization</td><td>More customization available</td></tr>
<tr><td>Limited capability</td><td>Extensive charts to pick from</td></tr>
<tr><td>Limited applications created using Flash or JavaApplet</td><td>Used to create RIA;Works very well with Web standards technologies such as HTML5,CSS3,JS,SVG and DOM</td></tr>
<tr><td>Limitations as many of the chart's capabilities are encapsulated.</td><td>Flexibility; In D3.JS, developer has to only worry about the data and how the data needs to be represented is completely flexible.</td></tr>
</table>

