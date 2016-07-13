## LayoutMenu
Xenomia adds an additional type of menu called **LayoutMenu**. The position of LayoutMenu items is completely defined in MENUDEF - there is no default layout or line spacing. Fonts and text colors are customizable. Most notably, LayoutMenu includes several dynamic items that change their appearance and become active in response to an ACS Global Array.

#### How Dynamic Items Work
Dynamic items are controlled by ACS global arrays. The index of the array being compared is the user's playerNumber. ACS scripts that alter global arrays to change LayoutMenu items should call PlayerNumber() to get the local player's index.

The example below changes the correct index of a global array named menu_test to 5. It uses PlayerNumber() to choose the correct index for the local player. If a LayoutMenu item on player 1's computer runs the script, index 0 of the array will be changed to 5. Only LayoutMenu items on player 1's computer will react to the change. If Player 2 opens their menu, the LayoutMenu items will still see a value of 0 until Player 2 runs the script themselves.

    Script "changeGlobal" (void)
    {
      int x = PlayerNumber();
      if (x >= 0)
      {
          menu_test[x] = 5;
          print(s:"Changing global index: ", d:x);
      }
    }

### LayoutMenu Items

For dynamic items, globalVar is the global array this item uses to determine its state. Comparator is the number that the index of globalVar must be equal to or greater than in order for the item to be active. When inactive, dynamic items cannot be selected and will be represented by disabledPatch. When active, they display enabledPatch instead and can be selected.

**GlobalPatchItem ( int globalVar, str enabledPatch, str disabledPatch, int comparator, int param )**
A patch item that switches between two different patches. It cannot be selected and is for decoration only.

GlobalPatchSubmenu
( int globalVar: which global array?, String submenu, String enabledPatch, String disabledPatch, int comparator: patch is enabled if variable is equal to or greater than this. (optional, defaults to 1), int param)

GlobalPatchCommand
( int globalVar: which global array?, String command, String enabledPatch, String disabledPatch, int comparator: patch is enabled if variable is equal to or greater than this. (optional, defaults to 1), int param )

