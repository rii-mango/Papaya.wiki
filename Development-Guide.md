## Development

1.  Download the source from the [Papaya GitHub project](https://github.com/rii-mango/Papaya/).
2.  Load <span class="code">tests/debug_local.html</span> or <span class="code">tests/debug_server.html</span> in your [favorite](http://www.jetbrains.com/webstorm/) JavaScript debugger.

* * *

## Building

See the [release folder](https://github.com/rii-mango/Papaya/tree/master/release) for the latest build or run <span class="code">papaya-builder.sh</span> to generate the build files yourself. This build tool can be used to customize Papaya for particular images or environments. See the [Papaya Builder](https://github.com/rii-mango/Papaya-Builder) project for more information about build tool parameters. See below for a few example usages:

<pre style="background:#fff;color:#3b3b3b;padding:8px;">papaya-builder.sh -nojquery -nodicom # smallest build</pre>

<pre style="background:#fff;color:#3b3b3b;padding:8px;">papaya-builder.sh # standard build</pre>

<pre style="background:#fff;color:#3b3b3b;padding:8px;">papaya-builder.sh -local -atlas # builds for local usage, encoding atlas image data in JavaScript</pre>

* * *

## Usage

See the project `tests` directory for many example use cases.

### Basic usage

The following html will render a blank viewer.

<pre style="background:#fff;color:#3b3b3b;padding:8px;"><span style="color:#7a7a7a"><!<span style="color:#7a7a7a"><span style="color:#016cff">DOCTYPE</span> html</span>&gt;</span>
<span style="color:#7a7a7a">&lt;<span style="color:#016cff">html</span> <span style="color:#963dff">xmlns</span>=<span style="color:#666">"http://www.w3.org/1999/xhtml"</span> <span style="color:#963dff">lang</span>=<span style="color:#666">"en"</span>&gt;</span>
    <span style="color:#7a7a7a">&lt;<span style="color:#016cff">head</span>&gt;</span>
        <span style="color:#7a7a7a">&lt;<span style="color:#016cff">link</span> <span style="color:#963dff">rel</span>=<span style="color:#666">"stylesheet"</span> <span style="color:#963dff">type</span>=<span style="color:#666">"text/css"</span> <span style="color:#963dff">href</span>=<span style="color:#666">"papaya.css"</span> /></span>
        &lt;<span style="color:#016cff">script</span> <span style="color:#963dff">type</span>=<span style="color:#666">"text/javascript"</span> <span style="color:#963dff">src</span>=<span style="color:#666">"papaya.js"</span>&gt;</<span style="color:#016cff">script</span>&gt;
        <span style="color:#7a7a7a">&lt;<span style="color:#016cff">title</span>&gt;</span>Papaya Viewer<span style="color:#7a7a7a"></<span style="color:#016cff">title</span>&gt;</span>
    <span style="color:#7a7a7a"></<span style="color:#016cff">head</span>&gt;</span>

    <span style="color:#7a7a7a">&lt;<span style="color:#016cff">body</span>&gt;</span>
        <span style="color:#7a7a7a">&lt;<span style="color:#016cff">div</span> <span style="color:#963dff">class</span>=<span style="color:#666">"papaya"</span>&gt;</<span style="color:#016cff">div</span>&gt;</span>
    <span style="color:#7a7a7a"></<span style="color:#016cff">body</span>&gt;</span>
<span style="color:#7a7a7a"></<span style="color:#016cff">html</span>&gt;</span>
</pre>

### Parameters usage

To load images automatically or specify other options to be applied when the page loads, you need to add a script block in the `head` portion of the HTML file. Create a parameter array, then reference this variable in the _papaya_ `div`.

<pre style="background:#fff;color:#3b3b3b;padding:8px;"><span style="color:#7a7a7a">&lt;<span style="color:#016cff">head</span>&gt;</span>
    ...
    &lt;<span style="color:#016cff">script</span> <span style="color:#963dff">type</span>=<span style="color:#666">"text/javascript"</span>&gt;
        <span style="color:#ff5600">var</span> params <span style="color:#069;font-weight:700">=</span> [];
        ...
    </<span style="color:#016cff">script</span>&gt;
<span style="color:#7a7a7a">&lt;<span style="color:#016cff">head</span>&gt;</span>

...

<span style="color:#7a7a7a">&lt;<span style="color:#016cff">div</span> <span style="color:#963dff">class</span>=<span style="color:#666">"papaya"</span> <span style="color:#963dff">data-params</span>=<span style="color:#666">"params"</span>&gt;</<span style="color:#016cff">div</span>&gt;</span>
</pre>

### URL query parameter usage

Parameters can also be specified via the URL. For example: http://example.com/papaya/index.html?worldSpace=true

### Nested usage

By default, a Papaya viewer will maximize itself to fit the webpage, but a viewer can also be nested within a div and placed alongside text or other graphics. Multiple viewers can be used on the same webpage in this way.

<pre style="background:#fff;color:#3b3b3b;padding:8px;"><span style="color:#7a7a7a">&lt;<span style="color:#016cff">div</span> <span style="color:#963dff">style</span>=<span style="color:#666">"width:600px; height:600px;"</span>&gt;</span>
    <span style="color:#7a7a7a">&lt;<span style="color:#016cff">div</span> <span style="color:#963dff">class</span>=<span style="color:#666">"papaya"</span> <span style="color:#963dff">data-params</span>=<span style="color:#666">"params"</span>&gt;</<span style="color:#016cff">div</span>&gt;</span>
<span style="color:#7a7a7a"></<span style="color:#016cff">div</span>&gt;</span>
</pre>

See [this example](https://github.com/rii-mango/Papaya/blob/master/tests/debug_server_nested.html) of using multiple nested viewers on the same page.

* * *

## Parameters

### Automatically loading images by URL

Give the relative path to the image files.

<pre style="background:#fff;color:#3b3b3b;padding:8px;">params["images"] = ["data/myBaseImage.nii.gz"];</pre>

<pre style="background:#fff;color:#3b3b3b;padding:8px;">params["images"] = ["data/myBaseImage.nii.gz", "data/myOverlay.nii.gz"];</pre>

If your image consists of multiple files (e.g., a DICOM series), group the files as an array.

<pre style="background:#fff;color:#3b3b3b;padding:8px;">params["images"] = [["data/series1image1", "data/series1image2"]];</pre>

### Automatically loading encoded images

Give the encoded data variable name.

<pre style="background:#fff;color:#3b3b3b;padding:8px;">params["encodedImages"] = ["myBaseImage"];</pre>

### Apply display options to a particular image

Give the image file name only (no path info).

<pre style="background:#fff;color:#3b3b3b;padding:8px;">params["myOverlay.nii.gz"] = {<span style="color:#666">"min"</span>: 4, <span style="color:#666">"max"</span>: 8, <span style="color:#666">"lut"</span>: <span style="color:#666">"Red Overlay"</span>};</pre>

### Image parameters

*   `min`: The display range minimum.
*   `max`: The display range maximum.
*   `minPercent`: The display range minimum as a percentage of image max.
*   `maxPercent`: The display range maximum as a percentage of image max.
*   `lut`: The color table name (built-in or custom).
*   `alpha`: The overlay image alpha level (0 to 1).
*   `parametric`: If true, loads two views of the same image, one in the positive and one in the negative range.
*   `negative_lut`: The color table name (built-in or custom) used by the negative side of the parametric pair.
*   `symmetric`: If true, sets the negative range of a parametric pair to the same size as the positive range.
*   `interpolation`: If true, image will have a smooth display (default true).

### Using custom color tables

Provide an array of color table objects, each with a `name` and `data` field. The `data` field contains an array of knots, each containing four values: distance along color table (0 to 1), red value (0 to 1), green value (0 to 1), blue value (0 to 1). The following example produces a "Red-to-Yellow-to-White" color table. You can also add a `gradation` field to specify if the color between knots should be interpolated or if it should be a constant color.

<pre style="background:#fff;color:#3b3b3b;padding:8px;">params["luts"] = [{<span style="color:#666">"name"</span>: <span style="color:#666">"Custom"</span>, <span style="color:#666">"data"</span>:[[0, 1, 0, 0], [.5, 1, 1, 0], [1, 1, 1, 1]]}];</pre>

### Atlases

Currently, only one loaded atlas is supported at a time and that atlas must be specified when building Papaya. To use the built-in atlas:

<pre style="background:#fff;color:#3b3b3b;padding:8px;">papaya-builder.sh -atlas</pre>

To use your own atlas in Papaya, first make sure it follows the [FSL Atlas Specification](http://ric.uthscsa.edu/mango/atlas_spec.html), the specify it when building:

<pre style="background:#fff;color:#3b3b3b;padding:8px;">papaya-builder.sh -atlas myAtlas.xml</pre>

Although only one atlas is supported at a time, if that atlas contains a [<transform> and <transformedname>](./atlas_spec.html) tag, the UI will allow the user to select between the two transform states. In that case, you can specify which state will be loaded by default using the `atlas` parameter.

<pre style="background:#fff;color:#3b3b3b;padding:8px;">params[<span style="color:#666">"atlas"</span>] = <span style="color:#666">"myAtlasName"</span>;</pre>

The built-in atlas supports two transform states: "Talairach (Nearest Grey Matter)" and "MNI (Nearest Grey Matter)".

### Global parameters

*   `papaya.Container.syncViewers`: If true, sync current coordinate in all viewers based on image indices.
*   `papaya.Container.syncViewersWorld`: If true, sync current coordinate in all viewers based on world space location.

### Display parameters

*   `showOrientation`: If true, automatically turn on orientation markers.
*   `smoothDisplay`: If false (defaults true), no linear interpolation is used when displaying images.
*   `radiological`: If true, automatically use radiological display mode.
*   `showRuler`: If true, the ruler will automatically be displayed.
*   `worldSpace`: If true, automatically use world space mode.
*   `syncOverlaySeries`: If true, will sync all overlays series to the same series point (default true).

### UI parameters

*   `combineParametric`: If true, parametric overlays will be combined into a single button/menu.
*   `expandable`: If true, an expand/collapse button will appear in the toolbar for nested viewers.
*   `fullScreenPadding`: If true, the viewer is padded with whitespace (default to true).
*   `kioskMode`: If true, the toolbar will be hidden and stored view preferences will be ignored.
*   `mainView`: The initial slice direction of the main view. Options: axial, coronal, sagittal (default axial).
*   `orthogonal`: If false (defaults true), a single slice direction will be displayed (see `mainView`).
*   `orthogonalTall`: If true, orthogonal slices will be arranged in a portrait orientation.
*   `showControls`: If false (defaults true), increment/decrement and goto buttons will be hidden.
*   `showControlBar`: If true (and `showControls` not false), control buttons will be displayed as a bar beneath the viewer.

### Misc parameters

*   `canOpenInMango`: If true, an 'Open in Mango' option will appear in each image button menu (experimental).
*   `coordinate`: The initial coordinate to navigate the viewer to (e.g., [0, 0, 0]). Type of coordinate depends on `worldSpace`.
*   `showEULA`: If true, the EULA will be shown automatically on first use.

## API

The following functions are added as a convenience for dynamically interacting with Papaya.

<pre style="background:#fff;color:#3b3b3b;padding:8px;"><span style="color:#af82d4">/* Reset a viewer.
 * {Number} index index of the Papaya container to reset (0 for a single viewer)
 * {Array} params array of parameters (optional)
 */</span>
papaya.Container.resetViewer(index[, params])
</pre>

<pre style="background:#fff;color:#3b3b3b;padding:8px;"><span style="color:#af82d4">/* Removes an overlay image.
 * {Number} index index of the Papaya container to reset (0 for a single viewer)
 * {Number} imageIndex index of the image to remove (>= 1 for overlays)
 */</span>
papaya.Container.removeImage(index, imageIndex)
</pre>

<pre style="background:#fff;color:#3b3b3b;padding:8px;"><span style="color:#af82d4">/* Adds an overlay image.
 * {Number} index index of the Papaya container to reset (0 for a single viewer)
 * {String} imageRef the image url or file reference
 * {Object} imageParams an associative array specifying image parameters (optional)
 */</span>
papaya.Container.addImage(index, imageRef[, imageParams])
</pre>

<pre style="background:#fff;color:#3b3b3b;padding:8px;"><span style="color:#af82d4">/* Hides an image.
 * {Number} index index of the Papaya container to reset (0 for a single viewer)
 * {Number} imageIndex index of the image to hide (0 for base image, >0 for overlays)
 */</span>
papaya.Container.hideImage(index, imageIndex)
</pre>

<pre style="background:#fff;color:#3b3b3b;padding:8px;"><span style="color:#af82d4">/* Shows an image.
 * {Number} index index of the Papaya container to reset (0 for a single viewer)
 * {Number} imageIndex index of the image to show (0 for base image, >0 for overlays)
 */</span>
papaya.Container.showImage(index, imageIndex)
</pre>