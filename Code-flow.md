First of all I need to fetch geoData for mapping the Netherlands.

```js
const url = "https://cartomap.github.io/nl/wgs84/gemeente_2020.topojson"; // the geodata for the map

fetch(url)
.then(response => response.json())
.then((data) => {
	var stadData = topojson.feature(data, data.objects.gemeente_2020); // Curran dataviz https://www.youtube.com/watch?v=Qw6uAg3EO64&list=PL9yYRbwpkykvOXrZumtZWbuaXWHvjD8gi&index=15
	renderMap(stadData); // render the mapdata
});
```

After that I create the projection and pathGenerator:
```js
const projection = d3.geoMercator()
	.center([5.116667, 52.17]) // https://github.com/mbergevoet/frontend-data/blob/master/frontend-data/index.js#L61
	.scale(6000)
	.translate([width/2, height/2]); // center the map based on the width and height from the svg element
const pathGenerator = d3.geoPath().projection(projection);
```

Now I can render the map through my own function `renderMap()`:
```js
function renderMap(data) {
	/* Create the base map */
	group.selectAll("path")
	.data(data.features)
	.enter()
	.append("path")
	.attr("d", pathGenerator)
	
	/* Add the "gemeente" names */
	group.selectAll("text") //https://stackoverflow.com/questions/13897534/add-names-of-the-states-to-a-map-in-d3-js
	.data(data.features)
	.enter()
	.append("svg:text")
		.text(obj => obj.properties.statnaam)
		.attr("fill", "white")
		.attr("x", (d) => {return pathGenerator.centroid(d)[0]})
		.attr("y", (d) => {return pathGenerator.centroid(d)[1]})
		.attr("text-anchor", "middle")
		.attr("font-size", "1pt")

	/* Add title tooltip */
	group.selectAll("path")
	.append("title")
		.text(obj => obj.properties.statnaam)	
}
```

Now the map is present!  
![image](https://user-images.githubusercontent.com/58043913/99078338-875d8880-25be-11eb-8fc8-5b0a29bb6a7f.png)

## Fetching parking data
Now I have to get the parking data from the RDW.

First I fetch the dataset with the areaId's and area descriptions(the same goes for the capacity dataset):
```js
let garageData;

fetch('https://opendata.rdw.nl/resource/adw6-9hsg.json?$limit=8352&$$app_token=zI34snM8XBhNRzxL50vrTeOLA')
.then(response => response.json())
.then((data) => {
	garageData = data;
});

//capacity data
let capacityData;

fetch('https://opendata.rdw.nl/resource/b3us-f26s.json?$limit=1567&$$app_token=zI34snM8XBhNRzxL50vrTeOLA')
.then(response => response.json())
.then((data) => {
	capacityData = data;
})
```

