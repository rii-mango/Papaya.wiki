### Orthogonal Viewer

The orthogonal slice viewer displays the axial, coronal, and sagittal plane intersecting the currently selected coordinate.   Above the viewer is the toolbar which may contain menus, image buttons and coordinate mode buttons.  Beneath the viewer is the coordinate and atlas label display area.  Other features may be turned on or off based on [configuration](https://github.com/rii-mango/Papaya/wiki/Configuration).

![](https://github.com/rii-mango/Papaya/blob/master/docs/images/viewer.png)

### Controlling the Viewer
Some of these controls options depend on configuration and may or may not be available.  The default configuration of Papaya should include all of these controls.

#### Mouse Controls
* (Left-click and drag) Change current coordinate.
* (Right-click and drag) Adjust brightness/contrast.
* (Ctrl/Command)(Left-click and drag) Adjust brightness/contrast.
* (Alt)(Left-click and drag) to zoom.
* (Alt)(Shift)(Left-click and drag) to pan when in zoomed state.
* (&lt;) or (,) Decrement the timepoint.
* (&gt;) or (.) Increment the timepoint.

#### Keyboard Controls
* (Spacebar) Cycle the main slice view.
* (Page Up) or (') Increment the axial slice.
* (Page Down) or (/) Decrement the axial slice.
* (Arrow Up) and (Arrow Down) Change the coronal slice.
* (Arrow Right) and (Arrow Left) Change the sagittal slice.
* (g) and (v) Change main slice, regardless of slice direction.
* (o) Navigate viewer to the image origin.

#### Button Controls
Depending on how the viewer is configured as well as the available space, on-screen button controls (e.g., move crosshairs, move within series, swap main view) may appear overlaid onto the main slice viewer or as a control bar beneath the viewer.

### Drag-and-drop
Image files can be dragged from the local file system and dropped onto the viewer in the browser window to load them.

### Menus
#### File Menu
From this menu you can select files to display in the viewer.

* _Add Image_. Opens a file dialog from which you can select an image to load.
* _Add Surface_. Opens a file dialog from which you can select a surface file.
* _Add [Image Name]_. Loads this image in the viewer.
* _Add DICOM Folder_. (Chrome Only) Opens a file dialog from which you can select a folder. All DICOM files in the folder will be processed and a selection dialog of all found series will be presented.
* _Add DTI Vector Series_. Opens a file dialog from which you can select a DTI vector series.
* _Close All_. Closes all loaded images in the viewer.

#### View Menu
From this menu you can select view options.

* _Orientation_ – Select whether orientation markers will be displayed.
* _Ruler_ – Select whether to display a ruler (ruler units are in millimeters).
* _Main Crosshairs_ – Select whether to display crosshairs on main slice view.
* _Lower Crosshairs_ – Select whether to display crosshairs on lower slice views.
* _Surface Planes_ – Select whether to display active slice planes on the surface view.

#### Settings Menu
From this menu you can change and store various application options.

* _Viewer Preferences_. Manage viewer preferences.
    * _Coordinate display of_ – Select whether the coordinate display pertains to the mouse or crosshairs location.
    * _Scroll wheel behavior_ – Select whether scroll wheel controls zoom or slice increment.
    * _Smooth display_ – Select whether to display actual voxels or smoothed images.
    * _Radiological display_ – Select whether to use Radiological or Neurological display convention.
* _Surface Preferences_. Manage surface viewer preferences.
    * _Background color_ – Select a background color for the surface viewer.

#### Help Menu
From this menu you can select help references.

* _Show Keyboard Reference_. Shows a list of keyboard commands.
* _Show Mouse Reference_. Shows a list of mouse commands.
* _Show License_. Shows End-User License Agreement.

### Toolbar
#### Image Stack
![](https://github.com/rii-mango/Papaya/blob/master/docs/images/papaya_image_stack.png) ![](https://github.com/rii-mango/Papaya/blob/master/docs/images/papaya_image_stack2.png) Each image loaded into the viewer is represented by an icon. Clicking an image stack icon will select that image as well as open a menu with more options. The coordinate display area shows the voxel values of the currently selected image.

Depending on the type of image which is loaded, different options may appear.  Below are three examples: a base image (left), a typical overlay (center) and a DTI image (right).

![](https://github.com/rii-mango/Papaya/blob/master/docs/images/papaya_image_stack_menu.png)
* _Show Header_. Displays a dialog with a raw dump of the image header.
* _Show Image Info_. Displays a dialog with a summary of image information, such as dimensions, orientation, etc.
* _Range_. Adjust the minimum and maximum of the display range. Image display range can also be adjusted by right-clicking and dragging within the main slice view.
* _Load Negatives_. Select to load another instance of this image with a negative display range.
* _Transparency_. Adjust the transparency level of overlays.
* _Color Table_. Select a different color table.
* _Open in Mango_. Select this to load the image in the desktop version of Mango.
* _Hide/Show Overlay_. Select this to hide or show the overlay.
* _Close Overlay_. Select this to remove the overlay from the display.
* _Display Colors_. Displays DTI images as RGB
* _Display Lines_. Displays DTI images as lines.
* _Display Lines & Colors_. Displays DTI images as colored lines.
* _Modulate with_. Opens a file dialog to select an image to modulate the DTI.
* _Modulation_. Adjust the modulation amount.
* _Rotation_. Rotate the the image about the X, Y, or Z axis.

### Rotation
The base image can be rotated about the X, Y, or Z axis.  The point of rotation can be selected as either the center of image space, the image origin, or at the current location of the crosshairs.

![](https://github.com/rii-mango/Papaya/blob/master/docs/images/rotation.png)


#### Coordinate Type Selection
![](https://github.com/rii-mango/Papaya/blob/master/docs/images/papaya_index_space.png) ![](https://github.com/rii-mango/Papaya/blob/master/docs/images/papaya_world_space.png) Select between world space or index space. To align images of different dimensions, based on millimeter distances from an origin, select world space.

#### Expand/Collapse Nested Viewer
![](https://github.com/rii-mango/Papaya/blob/master/docs/images/papaya_expand.png) ![](https://github.com/rii-mango/Papaya/blob/master/docs/images/papaya_collapse.png) Controls to expand or collapse nested viewers. When expanded, a nested viewer will occupy the entire page.