The following functions are added as a convenience for dynamically interacting with Papaya.

```javascript
/* Reset a viewer.
 * {Number} index index of the Papaya container to reset (0 for a single viewer)
 * {Array} params array of parameters (optional)
 */
papaya.Container.resetViewer(index[, params])
```

```javascript
/* Removes an overlay image.
 * {Number} index index of the Papaya container to reset (0 for a single viewer)
 * {Number} imageIndex index of the image to remove (>= 1 for overlays)
 */
papaya.Container.removeImage(index, imageIndex)
```

```javascript
/* Adds an overlay image.
 * {Number} index index of the Papaya container to reset (0 for a single viewer)
 * {String} imageRef the image url or file reference
 * {Object} imageParams an associative array specifying image parameters (optional)
 */
papaya.Container.addImage(index, imageRef[, imageParams])
```

```javascript
/* Hides an image.
 * {Number} index index of the Papaya container to reset (0 for a single viewer)
 * {Number} imageIndex index of the image to hide (0 for base image, >0 for overlays)
 */
papaya.Container.hideImage(index, imageIndex)
```

```javascript
/* Shows an image.
 * {Number} index index of the Papaya container to reset (0 for a single viewer)
 * {Number} imageIndex index of the image to show (0 for base image, >0 for overlays)
 */
papaya.Container.showImage(index, imageIndex)
```
