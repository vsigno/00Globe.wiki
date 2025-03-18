External sources can be used as well, the following example draws arc lines that connect London Heathrow Airport with other airports on the globe.

> [!NOTE]
> there is a current limitation of the globe component that does not play animation if a large amount of data is visualised on the same globe. A workaround is to split the data into different globe components. The secondary globe should use the parameter `show-globe:false`. The second globe is a `child` of the first one. This is needed to keep the logic of the `camera` and `controls` working

```html
<a-entity id="globeID" scale="0.003 0.003 0.003" class="collidable"
  globe="
   globe-image-url: https://upload.wikimedia.org/wikipedia/commons/0/04/Solarsystemscope_texture_8k_earth_daymap.jpg;
   bump-image-url: https://upload.wikimedia.org/wikipedia/commons/f/fb/Solarsystemscope_texture_8k_earth_normal_map.tif;">
  <!--Scale of the second Globe is 1 1 1 as it is relative to the parent entity -->
    <a-entity id="globeID2" class="not-collidable" scale="1 1 1" globe="show-globe:false"></a-entity>
</a-entity>

```

The component in this case needs a different schema to select both globes

```js
AFRAME.registerComponent('world-airport',{
  schema: {
      globe: { type: 'selector' },
      globeB: { type: 'selector' },
  },
init: function () {
    const globeEn = this.data.globe;
    const globeEnB = this.data.globeB;
    d3.json("https://raw.githubusercontent.com/nvkelso/natural-earth-vector/master/geojson/ne_10m_airports.geojson").then(function (data) {

  globeEn.setAttribute('globe', {
    labelsData: data.features,
    labelLat: d => d.geometry.coordinates[1],
    labelLng: d => d.geometry.coordinates[0],
    labelText: d => d.properties.name,
    labelDotOrientation: () => 'bottom',
    labelColor: () => 'rgba(255,255,255,1)',
    labelSize: 0.2,
    labelResolution: 1,
    labelIncludeDot: true,
  });

  globeEnB.setAttribute('globe', {
    //data.features represent the Array of the parsed GeoJson
    arcsData: data.features,
    //Lat and Lng of London
    arcStartLat: 51.509865,
    arcStartLng: -0.118092,
    //Lat and Lng of all the other Airports, d is the reference of data.features
    arcEndLat: d => d.geometry.coordinates[1],
    arcEndLng: d => d.geometry.coordinates[0],
    //Parameters of the arc visualisation
    arcDashLength: 0.25,
    arcDashGap: 1,
    arcDashInitialGap: () => Math.random(),
    arcDashAnimateTime: 4000,
    arcColor: () => [`rgba(0, 255, 0, 0.5)`, `rgba(255, 0, 0, 0.5)`],
    arcsTransitionDuration: 0,
    arcStroke:0.5,

    pointsData: data.features,
    pointLat: d => d.geometry.coordinates[1],
    pointLng: d => d.geometry.coordinates[0],
    pointColor: () => 'orange',
    pointAltitude: 0,
    pointRadius: 0.2,
    pointsMerge: true,
    pointResolution: 4,
  });
});
}
})
```

As in the previous examples, add the new component to an empty `entity`, but with the updated schema using the two references of the globes:

```html
<a-entity world-airport="globe:#globeID; globeB:#globeID2"></a-entity>
```

>[!NOTE]
> The Globe Component provides different forms of visualisation, such as arc links, labels, path lines, and extruded polygon. More information on the GitHub Repository of the [Globe Component](https://github.com/vasturiano/aframe-globe-component)


![Final Arc feed](https://github.com/vsigno/00Globe/blob/main/assets/img/globe07.jpg)