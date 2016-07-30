## LayoutMenu
Xenomia adds an additional type of menu called **LayoutMenu**. The position of LayoutMenu items is completely defined in MENUDEF - there is no default layout or line spacing. Fonts and text colors are customizable. Most notably, LayoutMenu includes several dynamic items that change their appearance and become active in response to an ACS Global Array.

#### How Dynamic Items Work
Dynamic items are controlled by ACS global arrays. The index of the array being compared is the user's playerNumber. ACS scripts that alter global arrays to change LayoutMenu items should call PlayerNumber() to get the local player's index.

The example below defines global array 2 and a script. The script changes the correct index of a global array named menu_test to 5. It uses PlayerNumber() to choose the correct index for the local player. If a LayoutMenu item on player 1's computer runs the script, index 0 of the array will be changed to 5. Only LayoutMenu items on player 1's computer will react to the change. If Player 2 opens their menu, the LayoutMenu items will still see a value of 0 until Player 2 runs the script themselves.

    #library "GLOBALTEST"
    #include "zcommon.acs"

    global int 2:menu_test[];

    Script "changeGlobal" (void)
    {
      int x = PlayerNumber();
      if (x >= 0)
      {
          menu_test[x] = 5;
          print(s:"Changing global index: ", d:x);
      }
    }

## LayoutMenu Items

Parameters   |    Format
------------ | -------------
Integer  |  **\<paramName\>**
String   |  **"\<paramName\>"**
Optional |  **[,\<paramName\>]**



### Layout and Options

**HoldKey \<scancode\>**
Defines a key that, if released, will close the menu. Ideally the same key should be used to open the menu. This way a menu can be active only when a key is held, rather than toggled on and off. The engine currently uses ASCII decimal scancodes as defined here: [scancode reference](http://www.asciitable.com/).

**Position \<x\>, \<y\>**

Sets the position of the next item. Any items without explicit x and y parameters need this, otherwise they will draw right on top of the previous element.

**Font \<"font name"\> [, \<"font color"\> ] [, \<"highlight color"\> ]**

**Selector \<"graphic"\>, \<x\>, \<y\>**

Changes the graphic used to indicate the currently selected menu item in a ListMenu. Graphic is the name of a graphic to use, "M_SKULL1" for example. using "-" as the graphic name will instead use the small cursor provided in the Console font, like in option menus, and will make it blink. The coordinates provided are offsets from the current menu item.

### Static Items

**StaticText \<x\>, \<y\>, \<"label"\>**

**StaticTextCentered \<x\>,\<y\>, \<"label"\>**

Ignores x and always draws horizontally centered on screen.

**StaticPatch \<x\>, \<y\>, \<"lumpName"\>**

**StaticPatchCentered \<x\>, \<y\>, \<"lumpName"\>**

Ignores x and always draws horizontally centered on screen.

### Selectable Items

**Command \<"label"\>, \<"command"\>**

Runs a ConsoleCommand.

### Dynamic Items
For dynamic items, globalVar is the global array this item uses to determine its state. Comparator is the number that the index of globalVar must be equal to or greater than in order for the item to be active. When inactive, dynamic items cannot be selected and will be represented by disabledPatch. When active, they display enabledPatch instead and can be selected. Since ACS globals are part of the game simulation, changes to the menu will only happen live in netgames since menus do not pause the game in multiplayer.

**GlobalPatchItem \<globalVar\>, \<"enabledPatch"\>, \<"disabledPatch"\>, \<comparator\> [,\<param\>]**

A dynamic patch item that switches between two different patches. It cannot be selected and is for decoration only.

**GlobalPatchSubmenu \<globalVar\>, \<"subMenu"\>, \<"enabledPatch"\>, \<"disabledPatch"\>, \<comparator\> [,\<param\>]**

Dynamic patch item that opens a submenu when selected.

**GlobalPatchCommand \<globalVar\>, \<"command"\>, \<"enabledPatch"\>, \<"disabledPatch"\>, \<comparator\> [,\<param\>]**

Runs a console command when selected.


### Examples
The MENUDEF entry below will show a menu with a large centered title, a command labeled ACTIVATE! that runs the script in the example at the top of this page, and two patch items that will initially be disabled and display a patch called SPPTA0. The two GlobalPatchCommand items will become active if the index corresponding to the player's playerNumber of global array 2 is greater than or equal to 5. When "ACTIVATE!" is selected, the script will run, changing the value of ACS global array 2 such that the patch items will change to MRPTA0 and be selectable. These items both call the same script, which presumably denigrates the player.
 
    LayoutMenu "TestMenu"
    {
	    StaticTextCentered 0, 16, "TITLE"
	    Position 90, 80
	    Command "ACTIVATE!", "", "pukename \"changeGlobal\""
	    Position 120, 120
	    GlobalPatchCommand 2, "pukename \"yousuck\"", "MRPTA0", "SPPTA0", "", 5, 0
	    position 180, 120
	    GlobalPatchCommand 2, "pukename \"yousuck\"", "MRPTA0", "SPPTA0", "", 5, 0
    }

