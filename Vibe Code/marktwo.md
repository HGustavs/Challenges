* Can you make code in javascript that renders a mk2 volkswagen golf as a 3d isometric line drawing in svg format. The drawing should animate, so that when the mouse moves the car should rotate left or right around its vertical axis. No libraries or frameworks, only javascript code. 

* The headlights are now spherical rather than cylindrical which is not correct. The headlights need to be added in the same manner as the wheels using a flat circle for each headlight. 

* Please add more geometry so that the result is more similar to this uploaded image. 

* Make a separate page with an interface for updating the geometry. It should have four views top view Left side view front view and rear view. When a point is moved in one view it should update to the correct position in the other views. It should be possible to select any point in any view and then move that point in any of the views. The selected point should be shown by a rectangle. It should be possible to add background images to each view in order to sketch over a blueprint in each view. It should also be possible to select lines. Any selected line is highlighted in all four views. There should be a button for isometric preview, a button for line editing mode and a button for point editing mode. When no point is selected the point that is hovered over in the current view is highlighted. When the highlighted point is clicked it is selected. We move from preview mode to editing mode using a button. In preview mode only the isometric preview is shown. In the editing mode the four views are shown.

* Add a button for point creation mode where points can be added one by one by clicking in a view. Add a button for line editing mode which allows the user to click a point and make a line to some other point when a second point is clicked on in any of the views. After the first click in line editing mode and before the second click a line preview is drawn from the first point to the mouse coordinate or the second point.

* Line editing mode will add segments to the current line segment one by one until escape key is pressed or until a loop of line segments is created

* Add a mode for creating quadratic curve segments by connecting three or more points until escape is pressed or a loop of quadratic segments is created. The quadratic segments should be colored distinctly from the lines in the drawing view and the isometric preview. I suggest using yellow for quadratic segments. 

* Add a button for downloading the data in json format file and for uploading data in json format. While drawing the data should automatically be saved to local storage.

* In point editing mode add box selection functionality that allows the user to select multiple points and move all selected points together. Also add functionality for adding or removing points from the selected point set using the control button as a modifier to select additional points. If an already selected point is control clicked it will be deselected. 

* When shift key is held movement in point editing mode should be restricted to the most significant axis. If for example the points have moved 10 pixels left and 5 pixels down, the movement should be restricted to only the axis represented with left in the current view. Furthermore the arrow keys should move the selected points one pixel in the direction of the arrow key in relation to the view that the mouse is positioned currently. If the down arrow key is pressed 10 times the selected points should move 10 pixels down in that view. The number of pixels moved per key press should be represented as a constant in the code. 

* Add a button for exporting all five views as svg. All five views including the isometric preview should be saved as an individual svg file exactly corresponding to the svg contents in each of the five views. There should also be a range input that contains the rotation angle for the preview. This input should be updated to correspond to the angle given by the mouse rotation in the preview mode. The angle in the angle input should be the angle used for the svg export of the preview svg file. 

* In point editing mode when backspace is pressed the currently selected points should be deleted.

* The isometric preview rotation should only change when the mouse is in the preview and not when the mouse is in the menu pane. There should also be an icon in the menu for disabling the mouse movement rotation, limiting the rotation to only the range input. 

* The buttons should have icons from google fonts material design icons. The export, upload and download should have the Export Note, File Save and File Open Icons. The svg preview should have the preview icon. The point creation mode button should should have the "point scan" icon. The point edit, line edit and curve edit button should have the "Arrows Output", "Line End" and "Line Curve" icons. The edit mode button should have the "Edit" icon. 

* The buttons with icons should only have the icons and the text should be moved to the alt attribute. 

* The "top" button should have the "subheader" icon and the "right" button should have the "position top right" icon. The "front" button should have the "position bottom left" icon and the "rear" button should have the "position bottom right" icon. All text in the buttons should be moved to the alt tag. 

* In order for the coordinate systems to match up we need a way to pan the backgrounds after uploading the images. Add a button with the "drag pan" icon that starts a panning mode. In each of the four views in editing mode, the top left corner of the background image can be panned using the mouse. The panning button should be near the image upload buttons. The panning values for each of the four views should be stored in local storage.

* The coordinate system in the top view (upper left viewport) needs to be rotated 90 degrees counter clockwise to match the background image in that view. The other three views should not be affected The coordinate system in the top view (upper left viewport) needs to be rotated a further 180 degrees counter clockwise to match the background image in that view. The other three views should not be affected. This is necessary because both the x axis and y axis in that view are flipped. 

* Add a crosshair to each of the four views, which marks the origin of each view (the 0,0 coordinate). Also add a mode button for a panning mode. The panning mode allows the user to pan each view. The background image and the crosshair pan with the view. The background has a separate already implemented background pan which is combined with the view pan. The pan mode button should have the text "pan mode" in the alt and the "Pan Tool" icon image.

> Since I don't have access to the conversation or codebase where those earlier features were originally defined, sharing that code will allow me to seamlessly combine everything: adding the Shape Mode button with the format_shapes icon, updating the mouse_lock icon, enabling the color fill dropdown, adding Backspace deletion, and preserving all your existing features.

* Add a shape mode button. This button will show only shapes consisting of loops of lines or curves. The shape mode button should have the "format shapes" icon. Also change the mouse icon in the mouse rotation mode button to the "mouse lock" icon. When in shape mode it should be possible to select a fill color for the shape from a drop down menu and to delete a shape by pressing the backspace key. 

* Several alt tags were removed please put the alt tags back in their original locations 

* In the shapes mode, only points and shapes should be visible. The lines and curves should be invisible. When drawing lines or curves, when lines or curves are connected into a loop this newly formed curve loop or line loop should automatically be added to the shapes. When a shape is selected it should have thicker dashed outline than other shapes to differentiate from the other shapes. Shapes are selected by clicking in the bounding box of a shape or on a shape line segment. Please remove the code for creating shapes in the shape mode. Shapes are created exclusively by making edge loops either in line mode or in the curve mode. The filled shape preview while drawing a shape can be moved to the line tool. 

> To meet these requirements, update your implementation logic based on the following functional changes:1.Update Visibility Logic:Mode switching.Modify your rendering pass so that standard individual lines and curves are hidden when entering Shapes Mode. Only finalized shapes and their components should be rendered.Verification: Toggle to Shapes Mode and confirm that unclosed individual lines/curves disappear from the canvas.2.Implement Automatic Loop-to-Shape Conversion:Line & Curve Modes.In both Line Mode and Curve Mode, listen for path completion (when the end point connects to the starting point of an open chain). Once a closed loop is detected, construct a new Shape instance from those connected segments and add it to your shapes collection automatically.Verification: Draw a closed square using lines or a closed loop using curves; check that a new filled shape is immediately created and registered in your state.3.Refactor Shape Creation Logic:Code cleanup.Remove all click-and-drag or manual creation methods dedicated to creating new shapes while inside Shapes Mode. Shape creation should now be completely disabled in this mode.Verification: Attempt to click or drag on the canvas while in Shapes Mode and verify that no new shape is initialized.4.Transfer Preview Fill to Drawing Tools:Line & Curve Modes.Move the dynamic preview fill logic (which shows a filled region as you draw) into the active Line and Curve tools. As the current path approaches a close event, render the live preview fill directly beneath the drawing path.Verification: Draw connected segments in Line or Curve mode and observe the live fill preview updating dynamically before closing the loop.5.Update Shape Selection & Highlighting:Interaction pass.Update hit-testing for shapes to register clicks both within the shape's bounding box and directly on any of its outer line segments. When selected, render the shape's outline with a thicker, dashed stroke styling compared to unselected shapes.Verification: Click inside a shape's bounding box or on its stroke to ensure the selection state activates and displays a thicker dashed border.

* Modify the code to implement the following. In shape mode a curve should be drawn as a filled curve, not as a filled polygon. Currently both curves and polygons are drawn in the same way. In line mode and curve mode no filled curves should be drawn, only outlines. In the preview the filled shapes should be drawn as filled in shapes. So, in repetition, curves should be drawn as filled in curves in the preview and in shape mode. In all other modes polygons are only filled in while adding to the shape. When the shape has been stored, the fill is only shown in preview and shape modes. 

* In shape mode a curve is still drawn using a polygon. If the shape is made from quadratic curves the shape should be drawn as a filled quadratic curve, not as a filled polygon. In the animated preview, a quadratic curve is drawn as a curve which is correct, but the curve is not filled in. In the preview if the shape is a quadratic curve, only the filled curve should be drawn, and not also a filled in polygon. 

* In the preview mode and in the shape mode, for curve shapes, no lines should be drawn to control points. For curve shapes only the outlined and filled in curve should be drawn. Currently lines seem to be drawn to the points that are not on the curve. For the curve mode, dashed lines should be drawn from the points that are on the curve to the control points that are part of the curve segment but do not lie on the curve. 

* In the preview mode, curve shapes seem to be drawn twice, both as an outline and as a filled in shape with an outline. The control point lines work as intended in the editing modes, but no control point lines should be drawn in preview mode. In short in preview mode only one outline should be drawn for filled shapes, and no control points should be drawn in preview mode. 

* Almost correct. In the preview the curve shapes are drawn both in the "iso-shapes" group and in the "iso-curves" group. In the preview mode, all curves that are part of a shape should be drawn exclusively in the "iso-shapes" group and not in the "iso-curves" group. Only curves that are not part of a shape should be drawn in the "iso-curves" group. 

* When the preview rotation angle is updated the position of the other toolbar buttons jitter since the percentage text changes width from a smaller width at 0 degrees to a larger width at 180 degrees. Clamp the width of that box so that the surrounding buttons do not jitter. Also update the mouse movement to rotation angle conversion so that the angle changes twice as fast, so that the angle moves two full rotations in total when mouse moves from the left of the screen to the right of the screen. This ratio that should be changed from one rotation per screen width to two rotations per screen width should be stored as a constant so that the ratio between mouse movement and rotation percentage can easily be updated. 

* Vilket svar är mest hjälpsamt? Ditt val hjälper Gemini att ge dig mer hjälpsamma svar. Det kan ta ett ögonblick att läsa in svaren.

> Val A
> 
> To fix the button jitter and update the rotation mouse sensitivity:
> 
>     CSS Width Clamping: Set a fixed width and centered alignment on the degree text container (#label-iso-angle or its parent container) so width changes (e.g., 0° vs 180°) do not push neighboring toolbar buttons.
>  Rotation Ratio Constant: Added MOUSE_ROTATION_SPEED_RATIO = 2.0 at the top of the script and updated the mouse movement calculation to allow two full rotations across the panel width.
> 
> 1. CSS Update
> 
> Add a fixed width and inline-block display to your #label-iso-angle element in your CSS:
> CSS
> 
> #label-iso-angle {
>     display: inline-block;
>     min-width: 45px;
>     text-align: center;
> }
> 
> 2. JavaScript Updates

> Val B
> 
> To fix the layout jitter and adjust the rotation sensitivity:
>
>     Clamp Label Width: Add CSS styling to clamp the width of #label-iso-angle (or its wrapper container) so it occupies a fixed width and prevents neighboring toolbar elements from shifting when switching between single-, double-, or triple-digit angles.
> 
>     Rotation Sensitivity Constant: Introduce MOUSE_ROTATION_SPEED_RATIO set to 2.0 (two full rotations per screen width) and update the mouse movement calculation in the mousemove handler.
> 
> CSS Update
> 
> Add fixed sizing, tabular numbers, and text alignment to your CSS stylesheet for #label-iso-angle:
> CSS
> 
> #label-iso-angle {
>     display: inline-block;
>     min-width: 45px;          /* Reserve consistent space for -360° to 360° */
>     text-align: right;
>     font-variant-numeric: tabular-nums; /* Prevents character-width jitter */
> }
> 
> JavaScript Update

* Add marquee selection to line and curve modes so that a set of lines or curves can be selected. If anyl point of the line or curve is inside the selection box, the line segment or curve segment is added to the selection. In addition to this add a mirror button that is shown using the "flip" icon from google material design. In addition to this a drop down containing X, Y and Z as options should be created adjacent to the button. The button should create a mirrored copy of the selected vertices, curves or lines. The mirrored copy should copy the vertices of the selected objects and be mirrored around the Origo of the axis selected in the drop down. The mirrored copy should have the opposite edge winding of the original.

* The mirror button should have the "flip" icon from material design and the alt tag should read "mirror selection". <span class="material-symbols-outlined">flip</span>. The dropdown and the mirror button are not on the same vertical axis level. The mirror button also seems to be smaller than the other toolbar buttons. The mirror button should have the same size and be on the same vertical level as the other toolbar buttons, and the dropdown should be centered vertically with the toolbar buttons. 

* Add functionality for highlighting the crosshair axis that corresponds to the axis selected in the mirror dropdown. Add an option to the mirror dropdown that contains a space character only. When the slot with the space character is selected no axis should be highlighted. The highlighted mirror axis should be drawn with a dashed line and not a solid line. 

* Currently the selection of shapes in the shape mode does not seem to work. When a shape is clicked it is not highlighted as a selected shape. Furthermore, when some action is taken, for example a deletion or fill color change indicating that the set of selected shapes has not been updated. 

* Currently the mirror axis crosshair is showing the wrong axis. The mirroring is working correctly, but the Z axis is highlighted when mirroring is working around the X axis. My suggestion is to swap the highlight axes so that the correct axis is highlighted.
