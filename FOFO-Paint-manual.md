# Wacom driver settings
Uncheck “Use Windows ink" function on Wacom driver's mapping tap.
If you using non-wacom tablet. I'm not sure it is working correctly.

When using a tablet, "set the right mouse key" to the pen button. It is convenient to use the right mouse button for selecting tools and some functions.

# Tool selection
![newtool2](https://user-images.githubusercontent.com/15816034/193027299-7c0a4c8b-76fc-4843-b01a-cf323483f8cc.png)

Place your cursor on the canvas and right-click to display the Tools menu.

Move the cursor to the tool icon you want to select and release the right mouse button to select it.

To move the canvas, click+drag the bright part of the toolbox. (Left+Right-click of the mouse)
- If you do not move the mouse cursor for 2 seconds while canvas movement is activated, the canvas background color changes to checkered. When coloring, you can easily check whether or not the color is the same as the background color.

The zoom tool, rotation tool, and image movement tool do not move the canvas and use tool-specific functions. (Click and drag)

To use the fill-pen, select the tool and then draw the desired area on the canvas. You can draw a polygon with a simple click.
When you right-click, three icons will appear. If you press the undo button, you can go back to the area you drew little by little. Place the cursor on the OK button and release the right-click to complete.

Quick side bar moves to the current mouse cursor. Right-click or click outside the sidebar to return to its original position.

[Click here](#How-to-use-Lasso-tool) for instructions on how to use the lasso tool.

The alphabet in parentheses is (right-handed shortcut, left-handed shortcut)

# Shortcuts

![keylayout3](https://user-images.githubusercontent.com/15816034/193725213-3673af60-1230-41e4-b3db-426dcc5f8954.png)

The green area is right-handed, and the blue area is left-handed. By default, press the key to enable the feature and turn it off when you release it.

## Default shortcuts
Function | Shortcut | Function | Shortcut
:-- | :-- | :-- | :--
Draw / Replay mode | `F1` or `f7`||
Capture mode | `Ctrl+C`
Save file | `Ctrl+S` | Save file as | `Ctrl+Shift+S`
Load file | `Ctrl+O` | Load file from clipboard | `Ctrl+V`

## Draw mode 
Function | Shortcut | Function | Shortcut
:-- | :-- | :-- | :--
Select layer 1 | `1` or `9` | Select layer 2| `2` or `0`
View only that layer ON/OFF| Press twice or more layer select shortcut ||
Check layer 1 | `1` + `w` or `9` + `i`|check layer 2 | `2` + `w` or `0` + `i`
Erase | `D` or `J` | Lasso | `R` or `Y`
Line | `Shift`         | Eye-droper |`C` or `M`
|||Select transparent color or cancel|`C`+`Space` or `M`+`Space`
Reference layer window | `T` | Fill pen | `Q` or `O` 
Adjust pen size | `F` `V` or `H` `N` | Adjust erase size |`D` + `F` `V` or `J`+`H` `N`
Adjust pen opacity | `G` `B` | Adjust erase opacity |`D`+`G` `B` or `J`+`G` `B`
Zoom in/out canvas | `W` or `I` | Move canvas | `Space`
Flip canvas horizontal| `A` or `L` | Rotate canvas | `S` or `K`
Move canvas image | `E` or `Y`
undo | `Z` or `.` | redo | `X` or `,`
Quick Side-bar|`S`+`D` or `J`+`K`

## Replay mode shortcuts
Function | Shortcut | Function | Shortcut
:-- | :-- | :-- | :--
Playback Start/Stop | `Enter` or `Space` | Playback Speed Control | `↑` `↓` or `F` `V` or `H` `N`
Jump frame by stroke units | `←` `→` or `Z` `X` or `.` `,`| Jump 1 frame | Press `Shift` while pressing the item key on the left
New file with current image|`F2`|
Delete front data|`F3`| Delete back data | `F4`

## Capture mode shortcuts
Function | Shortcut | Function | Shortcut
:-- | :-- | :-- | :--
Save image|`Ctrl+S` or `Ctrl+K`|Copy image to clipbaord|`Ctrl+C` or `Ctrl+M`
Rotate image|`S` or `K`|Flip image horizontal|`A` or `L`
Background color ON/OFF|`D` or `J`|Exit capture mode|`ESC`

# Pen options

![penoption1](https://user-images.githubusercontent.com/15816034/172030469-9247dc93-544c-40dd-969b-83e155b53aae.png)
Adjust pen shape, size, and pen smoothing

![layerfunc](https://user-images.githubusercontent.com/15816034/233364028-86793b20-593e-4902-a764-cc1fe170a49a.jpg)
- This is a layer selection box. The left side arrow is the function of swap the image of layer 1 and layer 2.

- Click on the text to select the layer. Click twice or more to display or cancel that layer individually.

- When the box is checked, only the move image tool and the lasso tool are activated. These two tools modify the image on both layers 1 and 2.
However, if the checkmark is on, only that layer can be edited.

- The right side arrow is the function of merge the layers.

![penoption3](https://user-images.githubusercontent.com/15816034/172030482-c152ee3f-711a-4529-a93b-fd19ba2289a4.png)
It feels like a pixel line.

![penoption4](https://user-images.githubusercontent.com/15816034/172030486-0e6b2f5f-f2f8-4138-8566-b1ae9fbf72e4.png)
Pen like air brush

![opabutton2](https://user-images.githubusercontent.com/15816034/193265927-55ffbbae-2465-4acf-9cbb-4035b78c4bb5.png)
Adjust pen opacity

# Color picker
![color1](https://github.com/guljam/2020FlashPaint/assets/15816034/f8c55682-4011-4e40-8b3c-ca64b17534f8)

- Click the Paper icon and select a color to change the background color.
- Click the Pen icon and select a color to change the pen color.
- Click the small box at the bottom of the Pen icon to select the color before it changes.
- Select the checked pattern to select a transparent color. It has the same function as the eraser, but you can also use the Line Tool or Fill-pen to erase colors like an eraser.
- To cancel the transparent color, select a different color.
- Click on the "RGB 0,0,0" part to manually enter RGB values.
- You can switch the value between RGB and HSV by clicking the "RGB" text in the "RGB 0,0,0" part. An error of about 1 value may occur during the process of switching values.
- When changing RGB values manually, you can use the left and right arrow keys or the tab key to move through r g b items, and use the up and down arrow keys to increase or decrease the value by 1. W A S D, I J K L keys can be used in the same way instead of the arrow keys.
- To complete your input, click somewhere else, or press Esc, Enter, or Space.

![image](https://github.com/guljam/2020FlashPaint/assets/15816034/6a4664c6-35a5-45a9-b129-08a988b65dd1)

- My Palette stores up to 90 colors.
- By multiple-clicking the “my palette” button, the hidden palette area can be expanded or hidden.
- After selecting a color, click on the My Palette box for about 1 second to manually register the color.
- If you click on the same location for a long time, you can cycle through the new color - the transparent color - and the previous color.
- You can move the color position by clicking + dragging the color.
- Clicking the "my palette" button for 1 second will erase all colors in the palette.

![color2](https://github.com/guljam/2020FlashPaint/assets/15816034/2ba0bbd4-616c-46c2-a54e-67a3791b67de)

- My Palette stores up to 100 colors.
- By multiple-clicking the “my palette” button, the hidden palette area can be expanded or hidden.
- After selecting a color, right-click on the My Palette box to manually register the color.
- When registering a color, if the same color already exists at that location, the color is deleted. In other words, you can register or delete a color by multiple-clicking the right-click button.
- You can move the color position by click + drag the color.
- You can erase all colors in the palette by right-clicking the “my palette” button for 3 seconds.

# Top menu
## Draw mode
![top1](https://user-images.githubusercontent.com/15816034/172030682-9760978c-5b9d-4900-8059-fb250bb2143c.png)
![top1-1](https://user-images.githubusercontent.com/15816034/172030709-76a58bd2-f5fd-459b-b43a-3a33043fbab2.png) This button changes to replay mode and drawing mode.

![top2](https://user-images.githubusercontent.com/15816034/172030683-7ccb08e5-1db5-49c4-9631-c1c4d21fff26.png) Button to change to capture mode.

![top3](https://user-images.githubusercontent.com/15816034/172030684-fa7e8eff-43a8-4644-ba35-24b4e4b5d90e.png) This is the Save button.The path and name are asked only for the first save. The next time you click it, it is saved with the path and name you specified.
- Right-click the Save button or press the shortcut 'Ctrl+Shift+S' if you want to save it with a new path and name.
- It makes *.png files and *.2020 files. The *.2020 file contains raw images and replay data. If you continue to draw we recommend that you load the *.2020 file
- Large image sizes and replay files can take longer to save. During the save process, some buttons are disabled.

![top4](https://user-images.githubusercontent.com/15816034/172030685-dee55e5d-1d52-42af-a28a-ca8b1d8ed5f8.png) This is the Load button. You can load *.2020 files and *.png, *.gif, *.jpg files.
- You can also drag and drop files to load image.
- The maximum resolution supported by the program is 2000x2000. If the image exceeds this resolution, it will be forcibly resized.

 ![top5](https://user-images.githubusercontent.com/15816034/172030686-8f981783-6048-4de3-bb8d-23c1dd409d51.png) If there is a copied image on the clipboard, this button is activated. 

- It is also activated even if image files and *.2020 files are copied to the clipboard.
- Shortcut key is 'Ctrl+V'.

![top6](https://user-images.githubusercontent.com/15816034/172030687-d3b7111e-4fc6-4c18-b68c-14180fb7310f.png) The button to create a new file. You can press the shortcut 'ESC' or 'Delete' twice.
- When a new file is created, the existing image and replay data will delet completely, so save the data before using it.

![top7](https://user-images.githubusercontent.com/15816034/172030688-4ea49673-d713-43e0-a183-c44a3e64f53e.png) Grid display button. Each press changes or turns off the grid spacing.

![top8](https://user-images.githubusercontent.com/15816034/172030689-a9b4d7f1-94f3-4d62-9201-f90a6be0b898.png) Button to change the tool menu position to left and right.

![top9](https://user-images.githubusercontent.com/15816034/172030690-fd0b5d3f-943a-4b56-a8af-77a4c6fa2ea4.png) This button that hides the tool menu.
- Move the cursor to the edge of the window to see the Tools menu.

![top10](https://user-images.githubusercontent.com/15816034/172030691-465cac10-e671-4484-847e-e35e3300c03e.png) This button that changes the color of the interface.

![newwindow](https://user-images.githubusercontent.com/15816034/193263209-f46148ca-29fd-455f-80c6-29ef02db7948.png) Displays a new window.
- This is a window where you can see canvas image.
- Right-click to adjust the window size to fit the image.
- With the window active, press esc key to close the window.
- You can move the position of the window by click+dragging inside the window.

![top11](https://user-images.githubusercontent.com/15816034/172030693-09d0e2f3-2253-4edc-8075-08706e54c4ff.png) This Button that shows program information.
- You can view the manual by language and there is a button to initialize the app.
- When a new version is detected, it changes to an exclamation mark display. Depending on the update, the application may be initialized, so please save the data before updating.
- If the update fails, please install the runtime to the latest version. https://airsdk.harman.com/runtime

## Replay mode

![rep1](https://user-images.githubusercontent.com/15816034/172031161-5004d7bf-8fde-4084-be14-53f83cbeb5ef.png) This button captures the image currently being drawn.

![top6](https://user-images.githubusercontent.com/15816034/172030687-d3b7111e-4fc6-4c18-b68c-14180fb7310f.png) Create a new file with the currently drawn image first.
- Once a new file is created, the existing image and replay data will delete completely, so save the data before using it.

![rep3-1](https://user-images.githubusercontent.com/15816034/181043728-64851b97-a830-4b4c-9919-1a7f167ff661.png) A button that delete the front/back part of the replay data.

Press this button for 2 seconds after moving to the desired point in the frame search bar.
Use this button to leave only the replay data you want.
You should be careful because the replay data operation also affects the picture you draw in draw mode.

- Go to the point of time you want in the frame search bar and press this button twice.
- You can edit the replay data with this buttons. Use this button to be careful because it also affects the picture you are drawing in the drawing mode.
- delete back data button functions same as undo.If used, the picture you are drawing in drawing mode returns to the point where the replay is being drawn.
- deleted data cannot be restored.


![rep5](https://user-images.githubusercontent.com/15816034/172031166-a63af1b2-1472-45fe-970d-e3eeb239180c.png) Zoom in/out canvas. Right-click to reset zoom.

![repfit](https://user-images.githubusercontent.com/15816034/197422680-0d6a2568-fb22-4f8b-a784-24a7b76984f7.png) Align the canvas to the center of the window. Every time you click, it turned ON/OFF.

![rep6](https://user-images.githubusercontent.com/15816034/172031167-42eb5419-d4c4-4585-9e67-f2ec0d9128de.png) Rotates the canvas. Click and drag 

![rep7](https://user-images.githubusercontent.com/15816034/172031275-edcaa712-2755-40d6-b1fe-d06594a7ada0.png) this button that draw image by stroke unit. Right-click this button, or press and hold the 'Shift' key to draw by 1 frame.

![reprepeat](https://github.com/guljam/2020FlashPaint/assets/15816034/71df26b1-f3be-48f7-8d9b-fa2cf6b68f1e) If this button is activated, the replay will repeat 10 seconds later when it ends.

![rep0](https://user-images.githubusercontent.com/15816034/172031160-b73481cd-691d-4c1a-b74c-52a72e317ea5.png) A bar that can control the replay speed.
- Not active if playback time is short.

## Capture mode
![image](https://github.com/guljam/2020FlashPaint/assets/15816034/c3b5ad3f-3422-49d0-af28-ca2f97d88f90)

- Click on the canvas to save the image.
- You can specify an area by clicking and dragging on the canvas.
- You can move the area by clicking and dragging inside the canvas area, or adjust the size by clicking and dragging the orange button at the bottom right of the area.
- To clear the selection area, right-click on the canvas.

![cap1](https://user-images.githubusercontent.com/15816034/172031636-159bcc58-899a-4615-b4f2-a90c0a95ffd2.png) Exit capture mode.

![cap2](https://user-images.githubusercontent.com/15816034/172031637-c89edf44-6af9-4db8-8483-76dfa43a1ab9.png) Save the full image.
- In capture mode, you can also save images by specifying areas with click+drag.

![capclip](https://user-images.githubusercontent.com/15816034/192659795-1ddcd674-aa1d-4814-809d-8d75104d74bd.png) Copy the entire or selected area to the clipboard. Once used, the button is disabled to prevent duplicate copies. If a new area is selected or the image is rotated/inverted, it will be reactivated.

![cap3](https://user-images.githubusercontent.com/15816034/172031638-48288a0b-c7d9-431f-817d-fbf3802b1794.png) Rotate image

![cap4](https://user-images.githubusercontent.com/15816034/172031639-2c49e674-516c-4149-98f4-c1d61235c15e.png) Flip image horizontal.

![cap5](https://user-images.githubusercontent.com/15816034/172031641-8f54a9b4-b811-4abb-bc5e-44b9dc314ff1.png) Transparent background ON/OFF.

![capstamp1](https://github.com/guljam/2020FlashPaint/assets/15816034/693f7d7e-371a-47de-97f8-f193857fb3e5) Add stamps to images. You can write a comment of up to two lines, and the saved date and app version are also displayed.

# How to use Lasso tool 
- select the Lasso tool button (or Press hold `R` `Y`) and draw the desired area on canvas. 
- With the menu displayed, click + drag the canvas to move the image in the area.

![lassotrace](https://user-images.githubusercontent.com/15816034/193026133-b5f0cd8c-99da-4222-b698-afa908afbba1.png) Tranfer the image of the selected area to the reference layer. If an image is already drawn on the reference layer, it continues to be drawn on it.

![lassolayerswap](https://github.com/guljam/2020FlashPaint/assets/15816034/eb9edd50-6f24-4349-adde-4f185ebde616)
Swaps the layer positions of the selected images. If you accidentally drew a line drawing on layer 2, you can use this function to move part of the image to layer 1. Cannot be used if one layer is invisible or checked.

![lassolayermerge](https://github.com/guljam/2020FlashPaint/assets/15816034/fdeeaee1-9d0f-4a36-b533-6b278e92650b) Merge the layers of the selected area into layer 2.

![lasso3](https://user-images.githubusercontent.com/15816034/174497388-def91772-41ce-4e92-86b1-81eca1077fe4.png) Flip horizontal the selected area.

![lasso4](https://user-images.githubusercontent.com/15816034/174497389-a055bff9-92ca-49d5-8d6d-83720849a452.png) Move the selected area by 1 pixel.

![lasso5](https://user-images.githubusercontent.com/15816034/174497390-f101fb73-5c53-40d7-a7a3-83da82139763.png) Copies the selected area.

![lasso6](https://user-images.githubusercontent.com/15816034/174497392-b4bdc991-5f08-43fc-b9e2-61a11d1cb5d3.png) Rotate or zoom in or out of the selected area.

# Reference layer
- The FOFO paint has one main layer for drawing, and the reference layer is located below the main layer.
- It's literally a layer that you can only refer to and it's used to draw lines neatly.
- Select Reference layer from the Tools menu to display a window.

![ref1](https://user-images.githubusercontent.com/15816034/172031885-570f0c39-afdd-4893-a806-31cbfbc3d159.png) Button to transfer current image to the reference layer.
- If an image is already drawn on the reference layer, it continues to be drawn on it.
- Press the Undo button to restore the original image.
- Draw a sketch on this layer, press this button to transfer image to the reference layer, and draw clean by referring to the image of the reference layer.

![ref2](https://user-images.githubusercontent.com/15816034/172031887-b4bcd7ca-7d65-40e1-95d1-ad2cb350d339.png) This is a button that loads another image into reference layer.
- The image in the reference layer is erased and the imported image is newly drawn.
- When you want to practice tracing, use this button to load the image.

![ref3](https://user-images.githubusercontent.com/15816034/172031888-515b753c-9d8b-4d6a-b03c-16891d27dde9.png) Button to copy images copied to the clipboard to the reference layer
- This button is activated if there is a copied image on the clipboard.

![ref5](https://user-images.githubusercontent.com/15816034/172031890-968b6647-e8af-49ad-b6ed-6bb545eeb6ce.png) Memory training button.
- If you press this button to close eye, the reference layer becomes invisible each time you draw. When you practice image trace, you can practice remembering the shape.

![ref6](https://user-images.githubusercontent.com/15816034/172031891-f2ff7470-a28e-4fea-8617-954a71a2e7af.png) Delete image of reference layer

![ref7](https://user-images.githubusercontent.com/15816034/172032165-11d5e768-687e-4b4f-8e86-136e0c9e3c9a.png)A bar that controls the transparency of the reference layer.
- When a new image is copied to the reference layer, transparency is readjusted to 50%.


# Adjust canvas size

- Hold down the `Ctrl` key or the mouse right click for a second to see a border around the canvas.

- Then click and drag the desired border to adjust the canvas to the desired size. No diagonal adjustment, only horizontal or vertical adjustments are possible.

- Release the `Ctrl` key or right-click to end the canvas sizing.

- When adjusting the canvas size, Hold the mouse cursor over the grid line that appears at the canvas boundary

- When you are resizing the canvas, you can resize the canvas with a specific ratio by placing the mouse cursor over the grid line that appears at the canvas boundary.

![snapresize](https://user-images.githubusercontent.com/15816034/198891449-27a86ac2-bc51-40e8-acdf-47e1ebe326cc.gif)

# Set app window size scaling

- When the window size scale is set to 125% or higher on a high-resolution monitor, set whether FOFO Paint UI scale is 1:1 or not.

- Find the fofopaint.exe. If you did a default installation, it's in the path "C:\Program Files (x86)\fofoPaint"

- Right-click fofopaint.exe and go to Properties. Click the Compatibility tab.

- Click Change high DPI setting, if the DPI override tab at the bottom of the new window is active, the UI of the FOFO PAINT app will maintain 1:1 scaling and If unchecked, it is slightly enlarged according to the magnification of the window size.

- If the high DPI setting does not change, click "Change for all users" and click Change high DPI setting again to set it.

# Manually reset the app
- For Windows operating system, go to < C:\Users\ [username] \AppData\Roaming\fofoPaint\LocalStore > or < %appdata%\fofoPaint\LocalStore > path to find the file. After deleting all these files and launching the app, the app initializes.

- Alternatively, search for the name "repdata" in file search, go to that location and delete all files.

# Default app settings
- This explanation is based on Windows users.
- When you save the file, a *.2020 file is created. When you double-click this file, you can select which app to connect.
- Click the app selection button on your PC, then go to the fofo paint installation path (C:\Program Files (x86)\fofoPaint) and click fofopaint.exe.
- If the default app is selected correctly, the icon of the *.2020 extension file will change to a FOFO.
- When you double-click the *.2020 file to run it, the fofo paint app will run and a drag & drop menu will appear.
- To load a previously saved picture without saving it, click “load file anyway”, or to save and load it, select “save then load file”.
- "Transfer to reference layer" is a button to transfer the image to the reference layer.