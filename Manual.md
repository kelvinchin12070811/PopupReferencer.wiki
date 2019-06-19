# User Guide of Popup Referencer

This is an protable utility which can be started by running the executable "PopupReferencer". The utility has
the interface as bellow.

![screenshoot](imgs/main_ui.jpg)

## Select Images

### Browse local button

The browse local button is the simplest way to select an image, click it and file dialogue will be pop up for
selecting image to load.

![screenshoot](imgs/load_btn_demo.jpg)

![screenshoot](imgs/load_img_dialogue.jpg)

### Drag and drop

The utility support drag and drop to select image to load but only one image at the time. Just drag an image
from File Explorer and drop it into the window of the utility.

![screenshoot](imgs/drag_n_drop.gif)

Besides, Popup Referencer also support images that served online with http or https, other network protocal
are not supported.

![online img](imgs/drag_browser.gif)

## Popups
Popups are the window or frame that place it self on the top most of the screen, Popups is the frames that
Popup Referencer use to present the reference images to the user.

There are two type of popups are supported currently which are Simple Popup and Advance Popup. Simple Popup
is a normal image viewer while Advance Popup have more function.

### Simple Popup

![simple popup](imgs/sim_popup.jpg)

The Simple Popup is the frame that represented as the simple image viewer which is surrounded by a blue
border. Simple Popup always fit the image presented by it self in the size of it, the image will be resized
when user resize the size of the popup.

To popup the image in Simple Popup, click the "Popup in Simple Popup" button

![popup](imgs/spopup.jpg)

### Advance Popup

![advance popup](imgs/adv_popup.jpg)

Advance Popup can be identified with it's red border, it is an enhancement of the Simple Popup. It does not
always fit the image within it self but it give user a lot more control on the reference image. Advance Popup
also allow user to pan the canvas if the image is larger then the frame size of it, it use the left mouse
button to pan the canvas.

![panning](imgs/panning.gif)<br>
_Panning in Advance Popup_

![panning](imgs/zoom.jpg)<br>
_Zoom in Advance Popup_

![panning](imgs/rotate.jpg)<br>
_Rotate in Advance Popup_

![panning](imgs/grid.jpg)<br>
_Grid overlay in Advance Popup_

![panning](imgs/flip.jpg)<br>
_Flip in Advance Popup_

To popup the image in Advance Popup, click the "Popup in Advance Popup" button

![popup](imgs/apopup.jpg)

### Close all popups

If close all popups is need, click the "Close all popups" button

![popup](imgs/close_all.jpg)

### Move and resize Popups

![resize](imgs/resize.png)

Popups can be resized by drag the bottom-right corner of it. Different popups mighthave different behaviour
when resizing. For example, Simple Popup will resize the image it presented to fit it's new size while
Advance Popup will not. Besides, Popups can be moved or relocated by dragging its frame.

![move](imgs/move.gif)<br>
_Moving popup_

### Actions on popups

Popup support a series of actions, this actions are listed in the right click context menu.

All of the popups support the following actions:
 1. Minimize popup - Minimize the popup to task bar.
 2. Close - Close the popup

![spopup_context](imgs/context_spopup.jpg)<br>
_Right click context menu of Simple Popup_

Advance Popup supprot more actions as bellow:
 1. Zoom - Scale image up or down.
 2. Rotate - Rotate image clockwise or counter clockwise.
 3. Grid - Apply grid or remove grid overlay of the image.
 4. Flip - Flip the image horizontally or vertically.
 5. Reset all - Reset entire canvas.

![spopup_context](imgs/context_apopup.jpg)<br>
_Right click context menu of Advance Popup_

Besides, Popups also support shortcut keys:
 1. Esc/Alt + F4 - Close Popup
 2. *Left mouse button - Pan canvas
 3. *Ctrl + Mouse wheel motion - Zoom in or out canvas
 4. *Shift + Mouse wheel motion - Rotate canvas
 5. *Shift + Alt + Mouse wheel motion - Rotate canvas with faster speed

_Note: * -> Advance Popup only_

## Supported image formats

Popup referencer support some of the common image formats which are listed as bellow

 1. JPEG/JPG
 2. PNG
 3. GIF

Note: Popup Referencer has poor support on SVG therefore is not listed

## Settings

Settings allow user to configure the utility, the avaliable options are listed as bellow:

 1. Enable high DIP scalling - Auto scale up the ui on higher dpi display, turn it off if encounter any
 problem on display.
 2. Language - Display language of the utility.