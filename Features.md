###Orthogonal Viewer

<img src="https://github.com/rii-mango/Papaya/blob/master/docs/viewer.png" align="left"/> The orthogonal slice viewer displays the axial, coronal, and sagittal plane intersecting the currently selected coordinate.   Above the viewer is the toolbar which may contain menus, image buttons and coordinate mode buttons.  Beneath the viewer is the coordinate and atlas label display area.  Other features may be turned on or off based on [configuration](https://github.com/rii-mango/Papaya/wiki/Configuration).

###Mouse Controls
* (Left-click and drag) Change current coordinate.
* (Right-click and drag) Adjust brightness/contrast.
* (Ctrl/Command)(Left-click and drag) Adjust brightness/contrast.
* (Alt)(Left-click and drag) to zoom.
* (Alt)(Shift)(Left-click and drag) to pan when in zoomed state.
* (&lt;) or (,) Decrement the timepoint.
* (&gt;) or (.) Increment the timepoint.

###Keyboard Controls
* (Spacebar) Cycle the main slice view.
* (Page Up) or (') Increment the axial slice.
* (Page Down) or (/) Decrement the axial slice.
* (Arrow Up) and (Arrow Down) Change the coronal slice.
* (Arrow Right) and (Arrow Left) Change the sagittal slice.
* (g) and (v) Change main slice, regardless of slice direction.
* (o) Navigate viewer to the image origin.

###Drag-and-drop
Image files can be dragged from the local file system and dropped onto the viewer in the browser window to load them.

###Menus
####File Menu
From this menu you can select files to display in the viewer.

* _Add Image_. Opens a file dialog from which you can select an image to load.
* _Add DICOM Folder_. (Chrome Only) Opens a file dialog from which you can select a folder. All DICOM files in the folder will be processed and a selection dialog of all found series will be presented.
* _Add [Image Name]_. Loads this image in the viewer.
* _Close All_. Closes all loaded images in the viewer.

####View Menu
From this menu you can select view options.

* _Orientation_ – Select whether orientation markers will be displayed.
* _Ruler_ – Select whether to display a ruler (ruler units are in millimeters).
* _Main Crosshairs_ – Select whether to display crosshairs on main slice view.
* _Lower Crosshairs_ – Select whether to display crosshairs on lower slice views.

####Options Menu
From this menu you can select various application options.

* _Preferences_. Manage application preferences.
    * _Coordinate display of_ – Select whether the coordinate display pertains to the mouse or crosshairs location.
    * _Scroll wheel behavior_ – Select whether scroll wheel controls zoom or slice increment.
    * _Smooth display_ – Select whether to display actual voxels or smoothed images.
    * _Radiological display_ – Select whether to use Radiological or Neurological display convention.
* _Show Keyboard Reference_. Shows a list of keyboard commands.
* _Show License_. Shows End-User License Agreement.