As we have seen, _AFrame_ components are used to further extend the functionalities of the scene (e.g. `orbit-controls`). It is possible to create custom components in JavaScript. Before its use, a component needs to be [registered](https://aframe.io/docs/1.5.0/introduction/writing-a-component.html#example-hello-world-component) using a specific syntax

```js
AFRAME.registerComponent("name-of-the-component", {
  init: function () {
    myFunction;
  },
});
```

The JS script can be added after the `</a-scene>` within a `script` tag in an external file. As best practice, the script should be added as [AFrame component](https://aframe.io/docs/1.7.0/introduction/writing-a-component.html#example-hello-world-component).

> [!NOTE]
> if an external JavaScript file is used, this needs to be added on the top of your `index.html` after the `AFrame` libraries. E.g. `<script src="./resources/js/custom-components.js"></script>`

To visualise a dataset on the surface of the globe we need to use an array of features with the geographic information stored as latitude and longitude.

The following component create an array (`gData`) of 300 random values that are used to generate red, white, blue and green bars from the surface of the globe.
The script set the attributes `pointsData`, `pointAltitude` and `pointColor` on the `globe` component using the `AFrame` function `.setAttribute()`.

```js
AFRAME.registerComponent('random-data',{
    schema:{
        globe:{ type: 'selector' },
    },
    init: function(){
    // Create random data
    const N = 300;
    const gData = [...Array(N).keys()].map(() => ({
      lat: (Math.random() - 0.5) * 180,
      lng: (Math.random() - 0.5) * 360,
      size: Math.random() / 1,
      color: ['red', 'white', 'blue', 'green'][Math.round(Math.random() * 3)]
    }));

    this.data.globe.setAttribute('globe', {
      pointsData: gData,
      pointAltitude: 'size',
      pointColor: 'color'
    });
    }
});
```
We can apply the new component as an attribute of any of the existing `a-entity` or a new empty `a-entity` to be added, to make it easier to read, after the globe creation. Depending of the ID used in the attribute of the property, it will be possible to add the data on different globes (if )

```html
<a-entity random-data="globe:#globeID"> </a-entity>
```

![Random data](https://github.com/vsigno/00Globe/blob/main/assets/img/globe05.jpg)

Using an external library such as [D3](https://d3js.org/) it is possible to provide additional control on the data to visualise.

* add the D3 library within the `head` of the HTML file.

```HTML
<!--AFrame version 1.7.0-->
  <script src="https://aframe.io/releases/1.7.0/aframe.min.js"></script>
  <!--Orbit Control version 1.3.2-->
  <script src="https://unpkg.com/aframe-orbit-controls@1.3.2/dist/aframe-orbit-controls.min.js"></script>
  <!--Globe Component-->
  <script src="https://unpkg.com/aframe-globe-component/dist/aframe-globe-component.min.js"></script>
  <!-- Custom Component -->
  <script src="./resources/js/custom-components.js"></script>
  <!--D3 Library https://d3js.org/-->
  <script src="https://d3js.org/d3.v7.min.js"></script>
  <!--module to parse CSV and fetch data https://runebook.dev/en/docs/d3/d3-fetch-->
  <script src="https://cdn.jsdelivr.net/npm/d3-fetch@3"></script>
```

As first dataset is a CSV file of the [World Cities Population 2024](https://github.com/vsigno/publicResources/raw/main/geodata/2024-worldcities-population.csv), we need to load also the additional module `d3-dsv`.

We can comment out the `a-entity` with the `random-data` component.

Create a new component named `world-population` 

```js
AFRAME.registerComponent('world-population',{
    schema:{
        globe:{ type: 'selector' },
           },
    init: function(){
    
    }
});
```

Inside the `init` function

```js
init: function () {
  const globeEn = this.data.globe;
  const weightColor = d3.scaleSequentialLog().domain([11097, 1378665000]).range(["yellow", "red"]);
  d3.csv("./resources/2024-worldcities-population.csv").then(function (data) {
      var filteredData = data.filter(function(d) {
          return d.capital === "primary"; //just the capitals
      });
      console.log(filteredData);
      globeEn.setAttribute('globe', {
          pointsData: filteredData,
          pointLat: d => d.lat,
          pointLng: d => d.lng,
          pointColor: d => weightColor(d.population),
          pointAltitude: d => Math.sqrt(d.population) * 1e-5,
          pointRadius: 0.25
      });
  });
}
```

The constant `weightColor` uses a built-in D3 function to compute the colour of the bars considering the domain (minimum and maximum value) of the dataset.
The `d3.csv` function:

* fetch, parse and pass the CSV dataset as variable `data`
* use the _filter_ function to select just the capitals 
* the `console.log(filteredData)` is useful to see how the data is formatted (e.g. name of the variables that we need to use) 
* the array is passed to the globe component using the AFrame function [setAttribute](https://aframe.io/docs/1.7.0/core/entity.html#setattribute-componentname-value-propertyvalue-clobber)

>[!NOTE]
> in the `setAttribute` function of the globe component we used the [arrow function syntax](https://www.w3schools.com/js/js_arrow_function.asp) just for clarity. E.g. the arrow function in _pointAltitude_ it is equivalent to write ```function(data){ return Math.sqrt(d.population) * 1e-5}```

The globe component can have multiple parameters. To visualise a label with the name of the country we can add the `labels` layer to the component just created

```js
AFRAME.registerComponent('world-populationb',{
  schema:{
    globe:{ type: 'selector' },
  },

init: function () {
  const globeEn = this.data.globe;
  const weightColor = d3.scaleSequentialLog().domain([11097, 1378665000]).range(["yellow", "red"]);
  d3.csv("./resources/2024-worldcities-population.csv").then(function (data) {
    var filteredData = data.filter(function(d) {
      return d.capital === "primary";
    });
  console.log(filteredData);

  globeEn.setAttribute('globe', {
    pointsData: filteredData,
    pointLat: d => d.lat,
    pointLng: d => d.lng,
    pointColor: d => weightColor(d.population),
    pointAltitude: d => Math.sqrt(d.population) * 1e-5,
    pointRadius: 0.25,

    labelsData: filteredData,
    labelLat: d => d.lat,
    labelLng: d => d.lng,
    labelAltitude: d => Math.sqrt(d.population) * 1e-5,
    labelDotRadius: 0.12,
    labelDotOrientation: () => 'bottom',
    labelColor: () => 'rgba(255,255,255,1)',
    labelText: d => d.city_ascii,
    labelSize: 0.4,
    labelResolution: 4
  });
});
}
});
```

![Population data](https://github.com/vsigno/00Globe/blob/main/assets/img/globe06.jpg)