

```javascript
var ctxManager = function() {
    this.loggedPoints = [];
};

ctxManager.menudata = {"label": "Test",
    "items": [
        {"label": "Log Point", "action": "Context-Log"},
        {"label": "Clear Points", "action": "Context-Clear"}
    ]
};

ctxManager.prototype.getContextAtImagePosition = function(x, y, z) {
    return ctxManager.menudata;
};

ctxManager.prototype.actionPerformed = function(action) {
    if (action === "Log") {
        var currentCoor = papayaContainers[0].viewer.cursorPosition;
        var coor = new papaya.core.Coordinate(currentCoor.x, currentCoor.y, currentCoor.z);
        this.loggedPoints.push(coor);
    } else if (action === "Clear") {
        this.loggedPoints = [];
    }

    papayaContainers[0].viewer.drawViewer();
};

ctxManager.prototype.drawToViewer = function(ctx) {
    var ctr;
    var slice = papayaContainers[0].viewer.mainImage;
    for (ctr = 0; ctr < this.loggedPoints.length; ctr += 1) {
        if (slice.sliceDirection === papaya.viewer.ScreenSlice.DIRECTION_AXIAL) {
            if (this.loggedPoints[ctr].z === slice.currentSlice) {
                var screenCoor = papayaContainers[0].viewer.convertCoordinateToScreen(this.loggedPoints[ctr], slice);
                ctx.fillStyle = "rgb(255, 0, 0)";
                ctx.fillRect(screenCoor.x, screenCoor.y, 5, 5);
            }
        }
    }
};

ctxManager.prototype.clearContext = function() {
    // do nothing
};
```