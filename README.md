# PeakFinder-API

This page contains information about embedding the [PeakFinder](https://www.peakfinder.com) mountain module to your website.

PeakFinder supports 3 different methods to embed a panel to a website:
- Url-Format: Create a link including latitude/longitude and some optional parameters to link to the [PeakFinder](https://www.peakfinder.com) website
- Embed with iFrame: Add an iFrame container to your website with latitude/longitude
- Embed with Canvas: Use Javascript for full control of the panel


## Url-Format

PeakFinder provides a simple interface that allows you to create a link to a certain viewpoint or to embed PeakFinder directly on your homepage as an iFrame.

PeakFinder URL Format
The following link opens the PeakFinder website with the given viewpoint:
https://www.peakfinder.com/?lat=42.8612&lng=-72.109&name=Monadnock&ele=941


The following links opens the PeakFinder app with the given viewpoint on your iOS or Android device:
- [peakfinder://?lat=42.8612&lng=-72.109](peakfinder://?lat=42.8612&lng=-72.109)
- [peakfinder://?lat=42.8612&lng=-72.109&name=Monadnock](peakfinder://?lat=42.8612&lng=-72.109&name=Monadnock)
- [peakfinder://?lat=42.8612&lng=-72.109&name=Monadnock&ele=941](peakfinder://?lat=42.8612&lng=-72.109&name=Monadnock&ele=941)
- [peakfinder://?lat=42.8612&lng=-72.109&name=Monadnock&ele=941&off=500](peakfinder://?lat=42.8612&lng=-72.109&name=Monadnock&ele=941&off=500)

More examples see here: [peakfinder.com/about/resources/apitest/](https://www.peakfinder.com/about/resources/apitest/)

### Arguments

Additionally to the required parameters lat and lng you can add the following arguments:

| Key	| Argument | Description |
| -------------| -------- | ---- |
| lat |	Latitude (required)	| Float value, Wgs84 Format (lat=42.8612) |
| lng	| Longitude (required) | Float value, Wgs84 Format (lng=-72.1092) |
| name |	Name of the viewpoint (optional) | Text (name=Monadnock%20Mountain), replace spaces with %20 |
| ele | Elevation (optional) | Integer (ele=941) |
| off | Elevation offset (optional) | Integer (off=100) |
| azi | Azimuth (optional) | Float 0.0 .. 360.0 (azi=90.0) |
| alt | Altitude (optional) | Integer -25.0 .. 25.0 (alt=0.0) |
| fov | Field of view (optional) | Integer 8 .. 90.0 (fov=45.0) |
| date | Current date (optional). Used for Sun and moon paths. | ISO 8601 date format: 2025-06-18T13:45:13Z |
| teleazi & telealt | Azimuth and altitude for displaying the telescope (optional, but both values are required) | Floats 0..360 (teleazi=90.5&telealt=4.5) |

***

## Embed with iFrame

With the following code you can embed PeakFinder directly to your homepage.
Check out this example page: [basicexample_iframe.html](https://fabiz.github.io/PeakFinder-API/basicexample_iframe.html).


```html
<iframe src="https://www.peakfinder.com/embed/?lat=42.8612&lng=-72.1092&name=Monadnock%20Mountain&ele=941&zoom=5&azi=255"
    frameBorder="0" width="100%" height="570" name="peakfinder">
<p>Your Browser do not support iFrames.</p>
</iframe>
```
***

## Embed with canvas

This method gives you the most flexibility. You can use Javascript to control the PeakFinder module.

Check out these example pages: [basicexample_canvas.html](https://fabiz.github.io/PeakFinder-API/basicexample_canvas.html) (panorama), [basicexample_canvas_snapshot.html](https://fabiz.github.io/PeakFinder-API/basicexample_canvas_snapshot.html) (a photo with the mountain names; it opens with a sample photo, or open your own), [basicexample_canvas_pointat.html](https://fabiz.github.io/PeakFinder-API/basicexample_canvas_pointat.html) (what is under the mouse, with the telescope disabled), [basicexample_canvas_geojson.html](https://fabiz.github.io/PeakFinder-API/basicexample_canvas_geojson.html) (GeoJSON points in the panorama) and [extendedexample_locationtracking.html](https://fabiz.github.io/PeakFinder-API/extendedexample_locationtracking.html) (photos beside a map of where they look; the telescope's crosshairs as a dot on the map).
\
\
You must do the following steps:
- Include Javascript
- Create canvas tag
- Load script

### Include Javascript

Include https://www.peakfinder.com/script/peakfinder.1.0.min.js in your html header:

```html
<script async type="text/javascript" src="https://www.peakfinder.com/script/peakfinder.1.0.min.js"></script>
 ````

### Create Canvas Tag

Add the following canvas tag your your html body:

```html
<div class="content">
  <canvas id="pfcanvas" oncontextmenu="event.preventDefault()"> </canvas>

  <!-- you can also add an optional div that will be hidden when the PeakFinder modele has been loaded -->
  <div id="pfcanvasprogress">
    <div class="spinner" id="spinner">
    </div>
  </div>
</div>
```

 ### Load script

 Add the following script to load the module:

```javascript

if (PeakFinder.utils.caniuse()) {

  let panel = new PeakFinder.PanoramaPanel({
    canvasid: 'pfcanvas',
    locale: 'en' // attach to canvas
  })

  panel.init(function() {
    // inside here its save to use the panel

    panel.settings.distanceUnit(1) // use imperial (miles, feet) format

    panel.loadViewpoint(46.53722, 8.12610, 'Finsteraarhorn') // loads a viewpoint

    panel.addEventListener('viewpointjourney finished', function () {
      // animate to view: heading from true north, pitch above the horizon, field of view
      panel.camera({ heading: 209.0, pitch: 1.0, fov: 45.0 }, { duration: 2.0 })
    })
  });
}
```

To show a photo with the names of the mountains in it create a `SnapshotPanel`. The photo is
decoded in the browser and never uploaded:

```javascript

if (PeakFinder.utils.caniuse()) {

  let panel = new PeakFinder.SnapshotPanel({
    canvasid: 'pfcanvas',
    locale: 'en'
  })

  panel.init(function() {
    // inside here its save to use the panel

    document.getElementById('file').addEventListener('change', async function(e) {
      // the photo's EXIF position and direction place the labels;
      // lat/lng is the fallback for a photo without GPS position
      const result = await panel.loadPhoto(e.target.files[0], { lat: 46.62, lng: 8.04 })

      if (!result.hasHeading) panel.adjustMode(true) // let the user align the labels
    })

    document.getElementById('save').addEventListener('click', async function() {
      const jpeg = await panel.exportJpeg() // the labelled photo
      const a = document.createElement('a')
      a.href = URL.createObjectURL(jpeg)
      a.download = 'peakfinder.jpg'
      a.click()
    })
  });
}
```


* * *

# Javascript API Reference

## Version 1.0

### Common panel functions

These functions are available on the PanoramaPanel and the SnapshotPanel.


<a name="module_PeakFinder..addEventListener"></a>

### PeakFinder~addEventListener(eventname, callback)
Registers an event listenster that receives events from the panel.
This method must be called after the init() resp. asycinit() methode.
The PanoramaPanel supports the following events:
- 'viewpointjourney finished' : all data for a new viewpoint has been loaded 
- 'viewpoint changed' : viewpoint has changed
- 'sun changed': sun times have beeen changed. 
- 'moon changed': moon times have beeen changed. 
- 'poiinfo show': user has clicked to a peak name or uses the telescope. 
- 'telescope changed': the telescope was opened, moved or closed. The event data is what
  <code>telescope.center()</code> returns: null when it was closed.

The SnapshotPanel supports these:
- 'viewpointjourney finished': the panorama for the photo's viewpoint has been loaded. The event
  data holds the viewpoint.
- 'adjustmode changed': adjust mode was entered (true) or left (false), by a function call or by
  the user.
- 'telescope changed': the telescope was opened, moved or closed. The event data is what
  <code>telescope.center()</code> returns: null when it was closed.


| Param | Type | Description |
| --- | --- | --- |
| eventname | <code>string</code> | The name of the event (see list above) |
| callback | <code>function</code> | This function will be called when the requested event is dispached. 'args' will include event data. |

**Example**  
```js
panel.addEventListener('viewpointjourney finished', async function(args) {
  console.log(`viewpoint ready ${JSON.stringify(args)}`)
})
```
<a name="module_PeakFinder..registerCommandsCallback"></a>

### PeakFinder~registerCommandsCallback(command)
Registers a callback that receives commands/messages from the panel.
The panel will send a message when a specific event occured. E.g. when a
new viewpoint was loaded the command: \
<code> viewpoint changed lat=46.53722&lng=8.12610 </code> \
will be sent. 
Normally register to this callback can be skipped.


| Param | Type | Description |
| --- | --- | --- |
| command | <code>function</code> | function must have the format functioname(command). |

**Example**  
```js
panel.registerCommandsCallback(function(cmd) {
  console.log(cmd)
})
```
<a name="module_PeakFinder..updateData"></a>

### PeakFinder~updateData()
Loads the newest elevation (dem) and place (met) tiles, the way the update function of the
PeakFinder mobile apps does. It covers everything the panel has stored rather than only what is on
screen: every tile in its databases.

Only tiles whose local version is older than the published one are fetched, so a call with
nothing to update costs a few index requests and no more. The panel keeps drawing throughout and
redraws with the new data once the download finishes; there is nothing to await.

Call it after init(), and only when the user asked for it - it is a download.

**Example**  
```js
document.getElementById('update').addEventListener('click', function () {
  panel.updateData()
})
```
<a name="module_PeakFinder..pointAt"></a>

### PeakFinder~pointAt(x, y) ⇒ <code>Object</code>
Gets what is at a point of the canvas: the direction and, where the line of sight meets the
terrain, that point of the terrain - the values the telescope shows. Works on the PanoramaPanel and
the SnapshotPanel. Use it e.g. with the <code>disabletelescope</code> option to show your own
information under the mouse.

The coordinates are css pixels relative to the canvas, which is what a mouse event's
<code>offsetX</code>/<code>offsetY</code> give. The result is computed on the call and is cheap
enough for every mouse move.

**Returns**: <code>Object</code> - <code>{ azimuth, altitude }</code> in degrees (azimuth from true north, altitude
above the horizon), plus where there is terrain <code>distance</code> (meters),
<code>elevation</code> (meters), <code>elevationDiff</code> (meters, relative to the viewpoint's eye
height), <code>lat</code> and <code>lng</code>. null while no panorama is shown.  

| Param | Type |
| --- | --- |
| x | <code>number</code> | 
| y | <code>number</code> | 

**Example**  
```js
canvas.addEventListener('mousemove', function (event) {
  const p = panel.pointAt(event.offsetX, event.offsetY)
  if (p && p.distance !== undefined)
    console.log(`${p.azimuth.toFixed(1)}° ${(p.distance / 1000).toFixed(1)} km ${Math.round(p.elevation)} m`)
})
```
<a name="module_PeakFinder..init"></a>

### PeakFinder~init(callback)
Loads all the needed stuff for displaying the panel. Call this method only once.
The async callback will inform when the panel is ready. After this call additional
commands like <code>loadViewpoint</code> may be called.


| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | This function will be called when everything is ready |

**Example**  
```js
panel.init(function() {
  console.log('ready')
  // inside here you can use panel
  panel.loadViewpoint(46.53722, 8.12610, 'Finsteraarhorn')
  
});
```
<a name="module_PeakFinder..asyncinit"></a>

### PeakFinder~asyncinit()
Loads all the needed stuff for displaying the panel. Call this method only once.
Same as the init function but with support for the Javascript async pattern. After this call additional
commands like <code>loadViewpoint</code> may be called.

**Example**  
```js
async panel.asyncinit()

console.log('ready')
panel.loadViewpoint(46.53722, 8.12610, 'Finsteraarhorn')
```

* * *

## PeakFinder.PanoramaPanel

The panorama panel: a canvas rendering the PeakFinder mountain panorama. In addition to the
functions below it carries the <code>settings</code>, <code>style</code>, <code>viewpoint</code>,
<code>astro</code> and <code>telescope</code> sub objects documented further down.

<a name="module_PeakFinder.PanoramaPanel..PeakFinder"></a>

### PeakFinder.PanoramaPanel~PeakFinder : <code>object</code>
Constructor: Initialization of the PeakFinder PanoramaPanel. Pass the options in a Javascript dictionary:

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| canvasid | <code>string</code> | The id of the html canvas element. Default: 'canvas' |
| locale | <code>string</code> | The language locale of the module. Default: 'en'. Supported locales: en,de,fr,it,es,pt,ja,ko,zh-Hans,zh-Hant,nl,da,sv,nb,ca,pl,cs,sk,ro,ru,uk |
| bgcolor | <code>string</code> | A custom color for the background/sky. Normally the sky is white. For another color use the format '#rrggbb' (e.g. #87CEEB for sky color). |
| theme | <code>string</code> | 'dark' for dark-theme. otherwise 'light' theme will be shown |
| disableinfosheets | <code>boolean</code> | Disables showing the poi infosheet or the viewpoint infosheet when the users click on a peak label or the viewpoint |
| disabletelescope | <code>boolean</code> | Disables the telescope that opens when the user clicks on the terrain. Use <code>pointAt</code> to show your own information instead |

**Example**  
```js
let panel = new PeakFinder.PanoramaPanel({
  canvasid: 'pfcanvas', 
  locale: 'en'
}) // attach to canvas
```
<a name="module_PeakFinder.PanoramaPanel..loadViewpoint"></a>

### PeakFinder.PanoramaPanel~loadViewpoint(latitude, longitude, name, options)
Loads a viewpoint with the given coordinates and an optional name


| Param | Type | Description |
| --- | --- | --- |
| latitude | <code>number</code> |  |
| longitude | <code>number</code> |  |
| name | <code>string</code> | The viewpoint name. Optional |
| options | <code>Object</code> | Additional settings. Optional |
| options.animation | <code>string</code> | How the panorama moves to the new viewpoint. 'fly' (the default) uses the PeakFinder journey animation - it walks, flies or teleports depending on the distance to the current viewpoint. 'teleport' skips the animation and shows the new viewpoint immediately. |

**Example**  
```js
panel.loadViewpoint(46.53722, 8.12610, 'Finsteraarhorn') // animated (default)

panel.loadViewpoint(46.53722, 8.12610, 'Finsteraarhorn', {
  animation: 'teleport', // no animation
})
```
<a name="module_PeakFinder.PanoramaPanel..viewpointJourneyFinished"></a>

### PeakFinder.PanoramaPanel~viewpointJourneyFinished() ⇒ <code>boolean</code>
Checks if the viewpoint journey has been finished.

<a name="module_PeakFinder.PanoramaPanel..camera"></a>

### PeakFinder.PanoramaPanel~camera(cam, options) ⇒ <code>Object</code> \| <code>Promise.&lt;boolean&gt;</code>
Get/set the camera: the view direction and the field of view, in degrees. <code>heading</code> is the
direction from true north (0..360, east is 90), <code>pitch</code> the angle above the horizon (negative
below it), <code>fov</code> the horizontal field of view. Set any of them: the others keep their value,
also one an earlier call still animates, which ends at its earlier target. The heading takes the short way
round; pitch is limited to ±60° and fov to the range the user can zoom to, so a later
<code>camera()</code> gives the values in use. A 'camera changed' event follows every change, by the user
and by the page, during an animation once a frame.

The panel's methods name a camera's direction <code>heading</code> and <code>pitch</code>, and a
direction to a point (<code>pointAt()</code>, the telescope, the POIs) <code>azimuth</code> and
<code>altitude</code>.

**Returns**: <code>Object</code> \| <code>Promise.&lt;boolean&gt;</code> - Without <code>cam</code> the camera, e.g.
<code>{"heading":209.0,"pitch":1.0,"fov":45.0}</code> (an empty object before a viewpoint is loaded).
With <code>cam</code> a promise that resolves to true once the camera got there, to false before a
viewpoint is loaded  

| Param | Type | Description |
| --- | --- | --- |
| cam | <code>Object</code> | The values to set: <code>{ heading, pitch, fov }</code>, each optional. Omit to get the camera |
| options | <code>Object</code> | Additional settings. Optional |
| options.duration | <code>number</code> | The duration of the animation in seconds. Default: 0, at once |

**Example**  
```js
await panel.camera({ heading: 209.0, pitch: 1.0, fov: 45.0 }, { duration: 2.0 })

panel.camera({ heading: panel.camera().heading + 10 }) // turn 10° to the right

panel.addEventListener('camera changed', function (cam) {
  console.log(`looking to ${cam.heading}°`)
})
```
<a name="module_PeakFinder.PanoramaPanel..azimut"></a>

### ~~PeakFinder.PanoramaPanel~azimut(val, animationduration) ⇒ <code>number</code>~~
***Use method camera instead***

Get/set azimut.


| Param | Description |
| --- | --- |
| val | The azimut value in degrees |
| animationduration | The duration of the animation. If undefined no animation will be done. |

**Example**  
```js
await panel.azimut(120.0, 1.0) // set azimut with an animation time of 1 second

const azimut = panel.azimut() // gets azimut
```
<a name="module_PeakFinder.PanoramaPanel..altitude"></a>

### ~~PeakFinder.PanoramaPanel~altitude(val, animationduration) ⇒ <code>number</code>~~
***Use method camera instead***

Get/set altitude.


| Param | Description |
| --- | --- |
| val | The altitude value in degrees |
| animationduration | The duration of the animation. If undefined no animation will be done. |

<a name="module_PeakFinder.PanoramaPanel..fieldofview"></a>

### ~~PeakFinder.PanoramaPanel~fieldofview(val, animationduration) ⇒ <code>number</code>~~
***Use method camera instead***

Get/set field of view (zoom).


| Param | Description |
| --- | --- |
| val | The field of view (zoom) value in degrees |
| animationduration | The duration of the animation. If undefined no animation will be done. |

<a name="module_PeakFinder.PanoramaPanel..elevationOffset"></a>

### PeakFinder.PanoramaPanel~elevationOffset(val, animationduration) ⇒ <code>number</code>
Get/set elevation offset.


| Param | Description |
| --- | --- |
| val | The elevation offset in meters |
| animationduration | The duration of the animation. If undefined no animation will be done. |

**Example**  
```js
await panel.elevationOffset(200.0, 1.0) // set elevation offset to 200m animation time of 1 second

const elev = panel.elevationOffset() // gets elevation offset
```

<a name="module_PeakFinder.PanoramaPanel..addOverlay"></a>

### PeakFinder.PanoramaPanel~addOverlay(id, geojson, options) ⇒ <code>boolean</code>
Adds GeoJSON points to the panorama: each point is drawn where it is in the terrain, as a dot with
its name beside it, and only where it can be seen from the viewpoint - a point behind a mountain is
left out, or dimmed with <code>hidden: 'dim'</code>. Points only: <code>Point</code> and
<code>MultiPoint</code> features, also inside a <code>GeometryCollection</code>; lines and polygons
are skipped. A point's label is its <code>name</code> (else <code>title</code>) property, its colour
the <code>marker-color</code> property (simplestyle), else the overlay's <code>color</code>, else
pink. The overlay is identified by <code>id</code> for every later call, and adding an id that
already exists replaces it. Overlays stay when the viewpoint changes. Works on the PanoramaPanel
and the SnapshotPanel.

The height of a point follows KML's <code>altitudeMode</code>: <code>'clampToGround'</code> (the
default) puts it <code>height</code> metres above the terrain and ignores the coordinates' third
value, <code>'relativeToGround'</code> takes that value as metres above the terrain and
<code>'absolute'</code> as metres above sea level. A feature's own <code>height</code> property
wins over the option.

**Returns**: <code>boolean</code> - false if the document is not GeoJSON  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | The name of the overlay |
| geojson | <code>string</code> | The GeoJSON document, as text |
| options | <code>Object</code> | Optional |
| options.altitudeMode | <code>string</code> | 'clampToGround' (default), 'relativeToGround' or 'absolute' |
| options.height | <code>number</code> | Metres above the terrain where no third coordinate is taken. Default: 2 |
| options.hidden | <code>string</code> | 'hide' (default) leaves out the points the terrain hides, 'dim' draws them faded |
| options.color | <code>string</code> | The points' colour, '#rgb' or '#rrggbb', where a feature has no 'marker-color' |
| options.maxdist | <code>number</code> | Points further from the viewpoint, in metres, are left out |

**Example**  
```js
const response = await fetch('/huts.geojson')
panel.addOverlay('huts', await response.text(), { color: '#d0021b', hidden: 'dim' })

// an antenna 120 m above the ground: [lng, lat, 120]
panel.addOverlay('antennas', geojsontext, { altitudeMode: 'relativeToGround' })
```
Check out the example page [basicexample_canvas_geojson.html](https://fabiz.github.io/PeakFinder-API/basicexample_canvas_geojson.html).
<a name="module_PeakFinder.PanoramaPanel..setOverlayData"></a>

### PeakFinder.PanoramaPanel~setOverlayData(id, geojson) ⇒ <code>boolean</code>
Replaces the points of an overlay, keeping its options and its visibility.

**Returns**: <code>boolean</code> - false if there is no such overlay or the document is not GeoJSON  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | The name of the overlay |
| geojson | <code>string</code> | The GeoJSON document, as text |

<a name="module_PeakFinder.PanoramaPanel..showOverlay"></a>

### PeakFinder.PanoramaPanel~showOverlay(id, show) ⇒ <code>boolean</code>
Shows or hides an overlay. Its points stay loaded.

**Returns**: <code>boolean</code> - false if there is no such overlay  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | The name of the overlay |
| show | <code>boolean</code> |  |

<a name="module_PeakFinder.PanoramaPanel..removeOverlay"></a>

### PeakFinder.PanoramaPanel~removeOverlay(id) ⇒ <code>boolean</code>
Removes an overlay.

**Returns**: <code>boolean</code> - false if there is no such overlay  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | The name of the overlay |

<a name="module_PeakFinder.PanoramaPanel..overlays"></a>

### PeakFinder.PanoramaPanel~overlays() ⇒ <code>Array</code>
Gets the names of the overlays, sorted.

**Returns**: <code>Array</code> - the overlay ids (e.g. ['antennas', 'huts'])  

* * *

## PeakFinder.SnapshotPanel

The snapshot panel: a canvas showing a photo with the names of the mountains in it. Load a photo
with <code>loadPhoto</code>; its EXIF position and direction place the labels, and the user can
align them by hand in adjust mode. The labelled photo can be exported as a JPEG. It supports the
common panel functions (init, asyncinit, addEventListener, registerCommandsCallback) plus the
functions below. The photo never leaves the browser.

<a name="module_PeakFinder.SnapshotPanel..PeakFinder"></a>

### PeakFinder.SnapshotPanel~PeakFinder : <code>object</code>
Constructor: Initialization of the PeakFinder SnapshotPanel. Pass the options in a Javascript dictionary:

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| canvasid | <code>string</code> | The id of the html canvas element. Default: 'canvas' |
| locale | <code>string</code> | The language locale of the module. Default: 'en'. Supported locales: en,de,fr,it,es,pt,ja,ko,zh-Hans,zh-Hant,nl,da,sv,nb,ca,pl,cs,sk,ro,ru,uk |
| theme | <code>string</code> | 'dark' for dark-theme. otherwise 'light' theme will be shown |
| disabletelescope | <code>boolean</code> | Disables the telescope that opens when the user clicks on the terrain. Use <code>pointAt</code> to show your own information instead |
| disableinfosheets | <code>boolean</code> | Disables the peak info sheet, which opens when the user clicks on a peak label or when the telescope's crosshairs reach a peak, and the viewpoint info sheet. Use the 'telescope changed' event to show your own information instead |

**Example**  
```js
let panel = new PeakFinder.SnapshotPanel({
  canvasid: 'pfcanvas',
  locale: 'en'
})

panel.init(async function() {
  // inside here its save to use the panel
  document.getElementById('file').addEventListener('change', async function(e) {
    const result = await panel.loadPhoto(e.target.files[0], { lat: 46.62, lng: 8.04 })
    if (!result.hasLocation) console.log('no GPS in the photo: placed at the fallback position')
  })
})
```
<a name="module_PeakFinder.SnapshotPanel..loadPhoto"></a>

### PeakFinder.SnapshotPanel~loadPhoto(photo, options) ⇒ <code>Promise.&lt;Object&gt;</code>
Loads a photo into the panel. Its EXIF GPS position and direction (written by phones and most
cameras with a compass) place the mountain labels; a photo without a position is placed at the
fallback position of the options, and a photo without a direction faces north until it is aligned
in adjust mode. JPEG, PNG and WebP photos are supported. The photo is decoded in the browser and
never uploaded.

**Returns**: <code>Promise.&lt;Object&gt;</code> - Resolves to <code>{ hasLocation, hasHeading, width, height }</code>:
whether the photo carried its own position and direction, and the size it is shown at. Rejects
when the photo cannot be decoded or loaded.  

| Param | Type | Description |
| --- | --- | --- |
| photo | <code>File</code> \| <code>Blob</code> \| <code>ArrayBuffer</code> | The photo, e.g. a file from an html file input |
| options | <code>Object</code> | Additional settings. Optional |
| options.lat | <code>number</code> | Latitude of the fallback position, for a photo without GPS position |
| options.lng | <code>number</code> | Longitude of the fallback position |
| options.name | <code>string</code> | A name for the viewpoint. Optional |

**Example**  
```js
const result = await panel.loadPhoto(file, { lat: 46.62, lng: 8.04 })
if (!result.hasHeading) panel.adjustMode(true) // let the user align the labels
```
<a name="module_PeakFinder.SnapshotPanel..updatePhoto"></a>

### PeakFinder.SnapshotPanel~updatePhoto(photo) ⇒ <code>Promise.&lt;boolean&gt;</code>
Replaces the loaded photo with a new frame from the same camera, e.g. a webcam image every few
seconds. Only the pixels change: the viewpoint, the alignment, the labels, the zoom and an open
telescope stay as they are, and no panorama is loaded (no 'viewpointjourney finished' event).
Load the first frame with <code>loadPhoto</code> (with the camera's alignment in the photo or its
sidecar). A frame is shown at the size of that first photo, so it must have the same aspect
ratio; a frame of a different camera position or direction needs <code>loadPhoto</code>. A frame
whose decoding finishes after a newer one's is dropped.

**Returns**: <code>Promise.&lt;boolean&gt;</code> - Resolves to true when the frame is shown, false when a newer frame
came first. Rejects without a loaded photo, when the frame cannot be decoded or has another aspect
ratio.  

| Param | Type | Description |
| --- | --- | --- |
| photo | <code>File</code> \| <code>Blob</code> \| <code>ArrayBuffer</code> \| <code>ImageBitmap</code> | The new frame |

**Example**  
```js
await panel.loadPhoto(await (await fetch('webcam.jpg')).blob())
setInterval(async () => {
  const frame = await (await fetch('webcam.jpg', { cache: 'no-store' })).blob()
  await panel.updatePhoto(frame)
}, 5000)
```
<a name="module_PeakFinder.SnapshotPanel..setViewpoint"></a>

### PeakFinder.SnapshotPanel~setViewpoint(latitude, longitude, name)
Sets the position the photo was taken from, e.g. when the photo has no GPS position or a wrong
one. The panorama is reloaded for it and the labels are placed anew; a
'viewpointjourney finished' event follows.


| Param | Type | Description |
| --- | --- | --- |
| latitude | <code>number</code> |  |
| longitude | <code>number</code> |  |
| name | <code>string</code> | The viewpoint name. Optional |

**Example**  
```js
panel.setViewpoint(46.62413, 8.04120, 'Kleine Scheidegg')
```
<a name="module_PeakFinder.SnapshotPanel..adjustMode"></a>

### PeakFinder.SnapshotPanel~adjustMode(val) ⇒ <code>boolean</code>
Get/set adjust mode. In adjust mode the user aligns the labels with the photo by dragging, by
pinching (field of view) and by rotating; leaving it with <code>adjustMode(false)</code> keeps the
new alignment, <code>cancelAdjust()</code> restores the one from before. An 'adjustmode changed'
event follows every change.

**Returns**: <code>boolean</code> - Whether the panel is in adjust mode  

| Param | Type | Description |
| --- | --- | --- |
| val | <code>boolean</code> | true to enter, false to leave adjust mode. Optional |

**Example**  
```js
panel.adjustMode(true) // let the user align the labels
```
<a name="module_PeakFinder.SnapshotPanel..cancelAdjust"></a>

### PeakFinder.SnapshotPanel~cancelAdjust()
Leaves adjust mode and restores the alignment from before it was entered.

**Example**  
```js
panel.cancelAdjust()
```
<a name="module_PeakFinder.SnapshotPanel..resetAdjust"></a>

### PeakFinder.SnapshotPanel~resetAdjust()
Resets the alignment to the one from the photo's data (EXIF position and direction). Works in
adjust mode.

**Example**  
```js
panel.resetAdjust()
```
<a name="module_PeakFinder.SnapshotPanel..contours"></a>

### PeakFinder.SnapshotPanel~contours(val) ⇒ <code>boolean</code>
Get/set the terrain lines drawn over the photo (and into the export).

**Returns**: <code>boolean</code> - Whether the terrain lines are shown  

| Param | Type | Description |
| --- | --- | --- |
| val | <code>boolean</code> | true to show, false to hide the terrain lines. Optional |

**Example**  
```js
panel.contours(true)
```
<a name="module_PeakFinder.SnapshotPanel..terrainOpacity"></a>

### PeakFinder.SnapshotPanel~terrainOpacity(val) ⇒ <code>number</code>
Get/set how strongly the terrain overlay (the terrain lines drawn over the photo) shows, on the
screen and in the export: from 0 (not at all) to 1 (fully, the default). The overlay shows while
the user drags or zooms, and all the time with <code>contours(true)</code>. Kept when another
photo is loaded.

**Returns**: <code>number</code> - The opacity  

| Param | Type | Description |
| --- | --- | --- |
| val | <code>number</code> | The opacity, 0..1. Optional |

**Example**  
```js
panel.contours(true)
panel.terrainOpacity(0.5)
```
<a name="module_PeakFinder.SnapshotPanel..showPois"></a>

### PeakFinder.SnapshotPanel~showPois(val) ⇒ <code>boolean</code>
Get/set display of the peak labels and the other POIs (huts, lakes, ...) on the photo, on the
screen and in the export. Hidden ones cannot be clicked; the telescope still works.

**Returns**: <code>boolean</code> - Whether they are shown  

| Param | Type | Description |
| --- | --- | --- |
| val | <code>boolean</code> | true to show (the default), false to hide them. Optional |

**Example**  
```js
panel.showPois(false)
```
<a name="module_PeakFinder.SnapshotPanel..labelScale"></a>

### PeakFinder.SnapshotPanel~labelScale(val) ⇒ <code>number</code>
Get/set the size of the labels relative to the photo, on the screen and in the export. 1.0 is
the default; the PeakFinder website offers 0.8 (small), 1.0 (medium) and 1.25 (large).

**Returns**: <code>number</code> - The label scale  

| Param | Type | Description |
| --- | --- | --- |
| val | <code>number</code> | The label scale. Optional |

**Example**  
```js
panel.labelScale(1.25)
```
<a name="module_PeakFinder.SnapshotPanel..camera"></a>

### PeakFinder.SnapshotPanel~camera(cam, options) ⇒ <code>Object</code> \| <code>Promise.&lt;boolean&gt;</code>
Get/set the photo's alignment, also while it is being adjusted: the view direction (<code>heading</code>
from true north, 0..360, <code>pitch</code> above the horizon), the <code>roll</code> (the tilt of the
horizon) and the horizontal field of view across the photo (<code>fov</code>), all in degrees.
Set any of them: the others keep their value. Heading and pitch animate together: a call while they
animate starts over, a value not given still ends at its earlier target (at once without a duration).
The heading takes the short way round; pitch is limited to ±89°, roll to ±15° and fov to the range of
the adjust mode, so a later <code>camera()</code> gives the values in use.

Outside the adjust mode the new alignment becomes the photo's, as if the user had adjusted it;
<code>resetAdjust()</code> still goes back to the photo's own data. In the adjust mode it moves the
overlay like the user's drag: leaving it keeps it, <code>cancelAdjust()</code> restores the alignment from
before. It applies to the photo shown; the next <code>loadPhoto()</code> brings that photo's alignment,
<code>updatePhoto()</code> keeps it. A 'camera changed' event follows every change, by the user and by
the page, during an animation once a frame.

**Returns**: <code>Object</code> \| <code>Promise.&lt;boolean&gt;</code> - Without <code>cam</code> the alignment, e.g.
<code>{"heading":209.5,"pitch":1.2,"roll":-0.4,"fov":62.3}</code> (an empty object before a photo is
loaded). With <code>cam</code> a promise that resolves to true once the overlay got there, to false
before a photo is loaded or while it is exported  

| Param | Type | Description |
| --- | --- | --- |
| cam | <code>Object</code> | The values to set: <code>{ heading, pitch, roll, fov }</code>, each optional. Omit to get the alignment |
| options | <code>Object</code> | Additional settings. Optional |
| options.duration | <code>number</code> | The duration of the animation in seconds. Default: 0, at once |

**Example**  
```js
const cam = panel.camera()
console.log(`the photo looks to ${cam.heading} degrees`)

await panel.camera({ heading: 210.0, roll: 1.5 }, { duration: 0.5 })
```
<a name="module_PeakFinder.SnapshotPanel..exportJpeg"></a>

### PeakFinder.SnapshotPanel~exportJpeg() ⇒ <code>Promise.&lt;Blob&gt;</code>
Renders the labelled photo, at the photo's resolution, and returns it as a JPEG.

**Returns**: <code>Promise.&lt;Blob&gt;</code> - The JPEG (type 'image/jpeg')  
**Example**  
```js
const jpeg = await panel.exportJpeg()
const a = document.createElement('a')
a.href = URL.createObjectURL(jpeg)
a.download = 'peakfinder.jpg'
a.click()
```

* * *

## PeakFinder.PanoramaPanel.settings

The following setters and getters manage the settings of the panorama panel.

<a name="module_PeakFinder.Settings..theme"></a>

### PeakFinder.Settings~theme() ⇒ <code>number</code>
Get/set theme. \
0: light, 1: dark

**Example**  
```js
panel.settings.theme(1) // set to dark

const unit = panel.settings.theme() // gets dark
```
<a name="module_PeakFinder.Settings..distanceUnit"></a>

### PeakFinder.Settings~distanceUnit() ⇒ <code>number</code>
Get/set distance unit. \
0: metric, 1: imperial

**Example**  
```js
panel.settings.distanceUnit(1) // set to imperial

const unit = panel.settings.distanceUnit() // gets imperial
```
<a name="module_PeakFinder.Settings..coordsFormat"></a>

### PeakFinder.Settings~coordsFormat() ⇒ <code>number</code>
Get/set the coordinates format. \
0: degree (46°30'21"N 8°20'14"E), 1: decimal (46.2412°N 8.1342°E)

<a name="module_PeakFinder.Settings..projection"></a>

### PeakFinder.Settings~projection() ⇒ <code>number</code>
Get/set the projection. \
0: perspective, 1: cylindrical

<a name="module_PeakFinder.Settings..showSun"></a>

### PeakFinder.Settings~showSun() ⇒ <code>number</code>
Get/set display of the sun ecliptic. \
0: hide, 1: show

<a name="module_PeakFinder.Settings..showMoon"></a>

### PeakFinder.Settings~showMoon() ⇒ <code>number</code>
Get/set display of the moon ecliptic. \
0: hide, 1: show

<a name="module_PeakFinder.Settings..showGrid"></a>

### PeakFinder.Settings~showGrid() ⇒ <code>number</code>
Get/set display of the coordinate grid. \
0: hide, 1: show

<a name="module_PeakFinder.Settings..showPois"></a>

### PeakFinder.Settings~showPois() ⇒ <code>number</code>
Get/set display of the peak labels and the other POIs (huts, lakes, ...). Hidden ones cannot be
clicked; the telescope still works. On the SnapshotPanel use <code>panel.showPois()</code>. \
0: hide, 1: show (default)

<a name="module_PeakFinder.Settings..visibilityRange"></a>

### PeakFinder.Settings~visibilityRange() ⇒ <code>number</code>
Get/set the visiblitiy range in meters. \
valid range: 0..320000 (320km, 200mil)

<a name="module_PeakFinder.Settings..minimalElevation"></a>

### PeakFinder.Settings~minimalElevation() ⇒ <code>number</code>
Get/set the minimal elevation for the displayed peak names. \
valid range: 0..10000 (10000m, 32000feet)

<a name="module_PeakFinder.Settings..showZoomButtons"></a>

### PeakFinder.Settings~showZoomButtons() ⇒ <code>number</code>
Get/set the visibility of the +/- zoom buttons in the upper left corner. \
0: hide, 1: show

**Example**  
```js
panel.settings.showZoomButtons(0) // hide the zoom buttons
```
<a name="module_PeakFinder.Settings..showElevationOffsetControl"></a>

### PeakFinder.Settings~showElevationOffsetControl() ⇒ <code>number</code>
Get/set the visibility of the elevation offset control on the left hand side. \
0: hide, 1: show

<a name="module_PeakFinder.Settings..showSliders"></a>

### PeakFinder.Settings~showSliders() ⇒ <code>number</code>
Get/set the visibility of the slider button in the lower left corner. Hiding it also closes
the sliders it opens (date, time, visibility range, minimal elevation). \
0: hide, 1: show


* * *

## PeakFinder.style

These setters and getters manage the appearance of the panorama panel. In contrast to the
corresponding constructor options they may be used at any time. Panorama panel only.

<a name="module_PeakFinder.Style..backgroundColor"></a>

### PeakFinder.Style~backgroundColor(val) ⇒ <code>String</code>
Get/set the color of the background/sky. \
Normally the sky is white. Use the format '#rrggbb' (e.g. '#87ceeb' for sky color). \
In contrast to the <code>bgcolor</code> constructor option this may be called at any time.


| Param | Description |
| --- | --- |
| val | The background color in the format '#rrggbb'. Named css colors (e.g. 'skyblue') are supported as well. |

**Example**  
```js
panel.style.backgroundColor('#87ceeb') // set the sky to sky blue

const color = panel.style.backgroundColor() // gets '#87ceeb'
```

* * *

## PeakFinder.viewpoint

These methods return information about the current viewpoint. Panorama panel only.

<a name="module_PeakFinder.Viewpoint..name"></a>

### PeakFinder.Viewpoint~name() ⇒ <code>String</code>
Gets the viewpoint name.

**Returns**: <code>String</code> - the viewpoint name  
<a name="module_PeakFinder.Viewpoint..coordsdecimal"></a>

### PeakFinder.Viewpoint~coordsdecimal() ⇒ <code>String</code>
Gets the viewpoint coordinates in decimal format.

**Returns**: <code>String</code> - the coordinates in decimal format (e.g. 46.53722°N, 8.12610°E)  
<a name="module_PeakFinder.Viewpoint..coordsdegree"></a>

### PeakFinder.Viewpoint~coordsdegree() ⇒ <code>String</code>
Gets the viewpoint coordinates in degree format.

**Returns**: <code>String</code> - the coordinates in degreee format (e.g. 46°32'13''N, 8°07'33''E)  
<a name="module_PeakFinder.Viewpoint..elevation"></a>

### PeakFinder.Viewpoint~elevation() ⇒ <code>number</code>
Gets the viewpoint elevation in meters.

**Returns**: <code>number</code> - the elevation in meters  

* * *

## PeakFinder.astro

These methods can be used to set the current date/time and to return sunrise/sunset, moonrise/moonset times. Panorama panel only.

<a name="module_PeakFinder.Astro..currentDateTime"></a>

### PeakFinder.Astro~currentDateTime(year, month, day, hour, minute)
Sets the date/time for the caluclation of sun and moon times


| Param | Type | Description |
| --- | --- | --- |
| year | <code>number</code> |  |
| month | <code>number</code> | (1..12) |
| day | <code>number</code> | (1..31) |
| hour | <code>number</code> |  |
| minute | <code>number</code> |  |

**Example**  
```js
panel.astro.currentDateTime(2022, 7, 12, 14, 30)
```
<a name="module_PeakFinder.Astro..currentDateTimeNow"></a>

### PeakFinder.Astro~currentDateTimeNow()
Sets the date/time to now

<a name="module_PeakFinder.Astro..sunTimes"></a>

### PeakFinder.Astro~sunTimes() ⇒ <code>Object</code>
Gets the time of sunrise, sunset.

**Returns**: <code>Object</code> - the sun times (e.g. {"sun":{"rise":"2025-04-07T06:50:59Z","set":"2025-04-07T20:11:59Z"}} )  
<a name="module_PeakFinder.Astro..sunTimes"></a>

### ~~PeakFinder.Astro~sunTimes() ⇒ <code>String</code>~~
***Use method sun instead***

Gets the time of sunrise, sunset.

**Returns**: <code>String</code> - the times (e.g. '↑05:54, ↓21:17')  
<a name="module_PeakFinder.Astro..moon"></a>

### PeakFinder.Astro~moon() ⇒ <code>Object</code>
Gets the time of moonrise, moonset.

**Returns**: <code>Object</code> - the sun times (e.g. {"moon":{"illum":"74.7%"},"sun":{"rise":"2025-04-07T14:11:59Z","set":"2025-04-08T05:32:59Z"}}  
<a name="module_PeakFinder.Astro..moonTimes"></a>

### ~~PeakFinder.Astro~moonTimes() ⇒ <code>String</code>~~
***Use method moon instead***

Gets the time of moonrise, moonset.

**Returns**: <code>String</code> - the times (e.g. '↑07:13, ↓22:33, 3.4%')  

* * *

## PeakFinder.telescope

These methods can be used to show/hide the telescope and get the direction to its crosshairs (azimuth, altitude), the distance and the elevation there. Panorama panel and snapshot panel.

<a name="module_PeakFinder.Telescope..show"></a>

### PeakFinder.Telescope~show()
Shows the telescope

**Example**  
```js
panel.telescope.show()
```
<a name="module_PeakFinder.Telescope..hide"></a>

### PeakFinder.Telescope~hide()
Hide the telescope

<a name="module_PeakFinder.Telescope..centerAzimut"></a>

### ~~PeakFinder.Telescope~centerAzimut() ⇒ <code>Number</code>~~
***Use method center instead***

Get the azimut of the telecope center

**Returns**: <code>Number</code> - azimut  
<a name="module_PeakFinder.Telescope..centerAltitude"></a>

### ~~PeakFinder.Telescope~centerAltitude() ⇒ <code>Number</code>~~
***Use method center instead***

Get the altitude of the telecope center

**Returns**: <code>Number</code> - altitude  
<a name="module_PeakFinder.Telescope..centerDistance"></a>

### PeakFinder.Telescope~centerDistance() ⇒ <code>Number</code>
Get the distance of the telecope center

**Returns**: <code>Number</code> - distance  
<a name="module_PeakFinder.Telescope..centerElevation"></a>

### PeakFinder.Telescope~centerElevation() ⇒ <code>Number</code>
Get the elevation of the telecope center

**Returns**: <code>Number</code> - elevation  
<a name="module_PeakFinder.Telescope..center"></a>

### PeakFinder.Telescope~center() ⇒ <code>Object</code>
Gets what the telescope's crosshairs point at. The 'telescope changed' event delivers the same
whenever the telescope is opened, moved or closed. Works on the PanoramaPanel and the SnapshotPanel.

**Returns**: <code>Object</code> - null while the telescope is closed, else <code>{ azimuth, altitude }</code> in
degrees, plus where the line of sight meets the terrain <code>distance</code> (meters),
<code>elevation</code> (meters), <code>elevationDiff</code> (meters, relative to the viewpoint's eye
height), <code>lat</code> and <code>lng</code>, and <code>poi</code> when the crosshairs mark a peak
(<code>{ id, name, elev, dist, azi, wgs }</code>, as the 'poiinfo show' event).  
**Example**  
```js
panel.addEventListener('telescope changed', function (center) {
  if (center && center.lat !== undefined) console.log(`the telescope shows ${center.lat}, ${center.lng}`)
})
```

* * *

## PeakFinder.utils

The following static util functions may be used for the initialization of the module.

<a name="module_PeakFinder.utils.caniuse"></a>

### PeakFinder.utils.caniuse() ⇒ <code>Boolean</code>
Checks if the browser supports the required technoligies to display the PeakFinder PanoramaPanel.

**Returns**: <code>Boolean</code> - True if showing PeakFinder module is supported  
<a name="module_PeakFinder.utils.isTouchDevice"></a>

### PeakFinder.utils.isTouchDevice() ⇒ <code>Boolean</code>
Checks if device has a touch screen.

**Returns**: <code>Boolean</code> - True if its a touch device  
<a name="module_PeakFinder.utils.hasMultiThreadingSupport"></a>

### PeakFinder.utils.hasMultiThreadingSupport() ⇒ <code>Boolean</code>
Checks if browser supports multithreading.

**Returns**: <code>Boolean</code> - True if multithreading is available  
<a name="module_PeakFinder.utils.hasSimdSupport"></a>

### PeakFinder.utils.hasSimdSupport() ⇒ <code>Boolean</code>
Checks if browser supports WebAssembly SIMD (needed by the multithreaded build).

**Returns**: <code>Boolean</code> - True if WebAssembly SIMD is available  
<a name="module_PeakFinder.utils.sleep"></a>

### PeakFinder.utils.sleep(timeout)
Non-blocking sleep function. Use this function to wait for a result of an async call.


| Param | Type | Description |
| --- | --- | --- |
| timeout | <code>number</code> | in seconds |

**Example**  
```js
panel.astro.currentDateTime(2022, 7, 12, 14, 30)

// it takes a moment until the suntimes are evaluated. so sleep for a second.
await PeakFinder.utils.sleep(1.0)
console.log(panel.astro.sunTimes())
```

* * *


@ [https://www.peakfinder.com](www.peakfinder.com)