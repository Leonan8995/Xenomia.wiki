## LayoutMenu
Xenomia adds an additional type of menu called **LayoutMenu**. The position of LayoutMenu items is completely defined in MENUDEF - there is no default layout or line spacing. Fonts and text colors are customizable. Most notably, LayoutMenu includes several dynamic items that change their appearance and become active in response to an ACS Global Array.

#### How Dynamic Items Work
Dynamic items are controlled by ACS global arrays. The index of the array being compared is the user's playerNumber. ACS scripts that alter global arrays to change LayoutMenu items should call PlayerNumber() to get the local player's index.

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

**GlobalPatchItem ( int globalVar, str enabledPatch, str disabledPatch, int comparator, int param )**
A patch item that switches between two different patches depending on the 

GlobalPatchSubmenu
( int globalVar: which global array?, String submenu, String enabledPatch, String disabledPatch, int comparator: patch is enabled if variable is equal to or greater than this. (optional, defaults to 1), int param)

GlobalPatchCommand
( int globalVar: which global array?, String command, String enabledPatch, String disabledPatch, int comparator: patch is enabled if variable is equal to or greater than this. (optional, defaults to 1), int param )

