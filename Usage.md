###Basic Usage
This is the simplest case and will render a blank viewer.
```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" lang="en">
    <head>
        <link rel="stylesheet" type="text/css" href="papaya.css" />
        <script type="text/javascript" src="papaya.js"></script>
        <title>Papaya Viewer</title>
    </head>

    <body>
        <div class="papaya"></div>
    </body>
</html>
```

###Parameters Usage
To load images automatically or specify other options to be applied when the page loads, you need to add a script block in the `head` portion of the HTML file. Create a parameter array, then reference this variable in the papaya `div`.
```html
<head>
    ...
    <script type="text/javascript">
        var params = [];
        ...
    </script>
<head>

...

<div class="papaya" data-params="params"></div>
```