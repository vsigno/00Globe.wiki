The [Globe Component](https://github.com/vasturiano/aframe-globe-component) is an efficient solution to visualise datasets using the WGS84 coordinate system.

Both CSV and GeoJson formats can be used as input data and [D3](https://d3js.org/) library can help to further improve the style and processing of the data.

* add the Globe Component library

```HTML
<!--AFrame version 1.7.0-->
  <script src="https://aframe.io/releases/1.7.0/aframe.min.js"></script>
  <!--Orbit Control version 1.3.2-->
  <script src="https://unpkg.com/aframe-orbit-controls@1.3.2/dist/aframe-orbit-controls.min.js"></script>
  <!--Globe Component-->
  <script src="https://unpkg.com/aframe-globe-component/dist/aframe-globe-component.min.js"></script>

```
* and add a `<a-entity>` with the attribute `globe` inside the previously created `a-entity` with id _containerexp_.

```HTML
 <a-entity id="globeID" scale="0.003 0.003 0.003" class="collidable" globe="
   globe-image-url: https://upload.wikimedia.org/wikipedia/commons/0/04/Solarsystemscope_texture_8k_earth_daymap.jpg;
   bump-image-url: https://upload.wikimedia.org/wikipedia/commons/f/fb/Solarsystemscope_texture_8k_earth_normal_map.tif;">
 </a-entity>
 ```  

The component `globe` has two additional properties `globe-image-url` and `bump-image-url`, they are used to apply a texture map, and a [bump map](https://en.wikipedia.org/wiki/Bump_mapping), on the surface of the 3D sphere. Custom [equirectangular images](https://en.wikipedia.org/wiki/Equirectangular_projection) can be used to change the appearance of the globe or to overlay additional information. A collection of Earth and other planets textures, license CC 4.0, can be found [here](https://www.solarsystemscope.com/textures/).

>[!NOTE]
> local production and development versions of the [Globe Component](https://github.com/vasturiano/aframe-globe-component/tree/master/dist); local production and development versions of [AFrame](https://aframe.io/docs/1.7.0/introduction/installation.html)

![Daymap Globe](https://github.com/vsigno/00Globe/blob/main/assets/img/globe02.jpg)

![Nightmap Globe](https://github.com/vsigno/00WebXR/blob/main/assets/img/globe03.jpg)

Multiple instances of the Globe can be created with their own texture, by changing the property `globe-image-url` with a different url, scale and position

``` HTML
<a-entity id="moon" class="collidable" position="0.7 0 0" scale="0.00075 0.00075 0.00075" globe="globe-image-url: https://upload.wikimedia.org/wikipedia/commons/2/26/Solarsystemscope_texture_2k_moon.jpg;"> </a-entity>
```

![Moon and Globe](https://github.com/vsigno/00Globe/blob/main/assets/img/globe04.jpg)

> [!NOTE]
> A simple animation can be created by placing the moon entity inside another entity (e.g. moon orbit) and adding an _animation_ property

```html
<a-entity id="moon-orbit" position="0 0 0" animation__orbit="property: rotation; to: 0 360 0; dur: 10000; easing: linear; loop: true">
  <a-entity id="moon" 
  class="collidable" 
  position="0.7 0 0" 
  scale="0.00075 0.00075 0.00075"
  globe="globe-image-url: https://upload.wikimedia.org/wikipedia/commons/2/26/Solarsystemscope_texture_2k_moon.jpg;">
  </a-entity>
</a-entity>
```
