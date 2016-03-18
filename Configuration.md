###Basics

Papaya can be configured to launch images or turn on/off certain features via a script block.  In the below example, an array of parameters called 'params' is created and referenced in the Papaya `div` as `data-params="params"`.
```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" lang="en">
    <head>
        <link rel="stylesheet" type="text/css" href="papaya.css" />
        <script type="text/javascript" src="papaya.js"></script>
        <title>Papaya Viewer</title>

        <script type="text/javascript">
            var params = [];
            params["images"] = ["data/myImage.nii.gz"];
        </script>
    </head>

    <body>
        <div class="papaya" data-params="params"></div>
    </body>
</html>
```

###Images
Image URL references can be specified using the `images` parameter.
```javascript
params["images"] = ["data/myBaseImage.nii.gz"];
```

More than one image can be loaded at at time.
```javascript
params["images"] = ["data/myBaseImage.nii.gz", "data/myOverlay.nii.gz"];
```

If your image consists of multiple files (e.g., a DICOM series), group the files as an array.
```javascript
params["images"] = [["data/series1image1", "data/series1image2"]];
```

Image data can be loaded as a Base64 encoded string.  This may be especially useful when creating a build of Papaya that is to load locally.  In this case, use the parameter `encodedImages` and reference a string of the variable name that contains the encoded data.
```javascript
params["encodedImages"] = ["myBaseImage"];
```

If you have a File reference to your data, you can load it using `files`.
```javascript
params["files"] = [myFile];
```

###Image Options
Certain options can be applied to image instances.  To specify an image, create a parameter of its name, without any path information and pass in a JavaScript object containing the options.
```javascript
params["myOverlayImage.nii.gz"] = {"min": 4, "max": 8, "lut": "Red Overlay"};
```

* `min`: The display range minimum.
* `max`: The display range maximum.
* `minPercent`: The display range minimum as a percentage of image max.
* `maxPercent`: The display range maximum as a percentage of image max.
* `lut`: The color table name (built-in or custom).
* `alpha`: The overlay image alpha level (0 to 1).
* `parametric`: If true, loads two views of the same image, one in the positive and one in the negative range.
* `negative_lut`: The color table name (built-in or custom) used by the negative side of the parametric pair.
* `symmetric`: If true, sets the negative range of a parametric pair to the same size as the positive range.
* `interpolation`: If true, image will have a smooth display (default true).