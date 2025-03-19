The dataset can also be passed as GeoJson. The [ne_110m_admin_0_countries.geojson](https://github.com/nvkelso/natural-earth-vector/blob/master/geojson/ne_110m_admin_0_countries.geojson) contains geometries as polygons. 

In this component, we want also to display the data on top of the Globe using two `a-troika-text` entities. We also want to make them face the user camera. To do that we need to load the `Look At component` component at the top of the `index.html` as well as the `aframe-troika-text` library

> [!NOTE]
> `a-troika-text` is the AFrame porting of [TroikaJS](https://protectwise.github.io/troika/troika-three-text/) three text. It is a more preformat alternative of inbuilt [a-text](https://aframe.io/docs/1.7.0/primitives/a-text.html), and it shares most of the [API](https://www.npmjs.com/package/aframe-troika-text). In order to use it we need to add the library in the head of the HTML, after the AFrame library

```html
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
  <!--AFrame Troika Text-->
  <script src="https://unpkg.com/aframe-troika-text/dist/aframe-troika-text.min.js"></script>
  <!--Look At component-->
  <script src="https://unpkg.com/aframe-look-at-component@0.8.0/dist/aframe-look-at-component.min.js"></script>
```

In the `index.html` file, at the end of the `a-scene`:
- add the two `a-troika-text` entities 
- add the reference `a-entity` to follow
- add the cursor `a-entity`. This entity will use the mouse position as the origin for the raycaster system. To optimise the performances, it is possible to define which objects can be selected using `class` or other selectors

```html
<a-entity cursor="rayOrigin: mouse; mouseCursorStylesEnabled: true;" raycaster="objects: .collidable; interval: 100"> </a-entity>
  <a-entity id="ref" geometry="" static-body="shape: box" scale="0.0 0.0 0.0"  ></a-entity>
  <a-troika-text id="globe-tooltip" look-at="#ref" position="0 0.4 0" font-size="0.05" align="center"></a-troika-text>
        <a-troika-text id="globe-tooltip-details" look-at="#ref" position="0 0.35 0" font-size="0.04" align="center"></a-troika-text>

```

Finally, we can create a new component to load the GeoJson data of the world countries


```js
AFRAME.registerComponent('world-countries', {
    schema: {
        globe: { type: 'selector' },
    },
    init: function () {
      const globeEn = this.data.globe;
  
    d3.json("./resources/ne_110m_admin_0_countries.geojson").then(function (data) {
      globeEn.setAttribute('globe', 'polygonsData', data.features);
  
      setTimeout(() => globeEn.setAttribute('globe', {
          polygonsTransitionDuration: 1000,
          polygonAltitude: feat => Math.max(0.1, Math.sqrt(+feat.properties.POP_EST) * 1e-10)
      }), 1000);
  
      globeEn.setAttribute('globe', {
        polygonCapColor: () => 'rgba(200, 0, 0, 0.6)',
        polygonSideColor: () => 'rgba(0, 100, 0, 0.4)',
        polygonStrokeColor: () => '#111',
        onHover: hoverObj => {
          console.log(hoverObj);
          let label = '', desc = '';
  
          if (hoverObj && hoverObj.type === 'polygon') {
              const d = hoverObj.data.properties;
  
              label = `${d.ADMIN} (${d.ISO_A2})`;
  
              desc = `${d.ADMIN}, Population: ${Math.round(+d.POP_EST / 1e4) / 1e2}M`
          }
          document.querySelector('#globe-tooltip').setAttribute('value', "" + label);
          document.querySelector('#globe-tooltip-details').setAttribute('wrap-count', '42');
          document.querySelector('#globe-tooltip-details').setAttribute('value', desc);
          ref.setAttribute('position', user.getObject3D('camera').position);
          globeEn.setAttribute('globe', 'polygonAltitude', d => (hoverObj && d === hoverObj.data) ? 0.12 : 0.06);
        }
      });
    })
    }
  });
```

The function `setTimeout` is used to animate the extrusion of the polygon. The value `1000` of `polygonsTransitionDuration` defines the time, in milliseconds, to complete the animation.

![Countries data](https://github.com/vsigno/00Globe/blob/main/assets/img/globe08.jpg)