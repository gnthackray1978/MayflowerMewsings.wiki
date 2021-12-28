There are 2 side drawers.

They are in : src\features\sidedrawer

**SideDrawer** this contains subapps(called functions) of the website
**TreeSelectionDrawer** this contains lists of family trees in the database together with people in them.

They are used in **< Main >**. 
They are opened and closed by state kept in redux. 
using **showFuncListDialog**and **showTreeSelectorDialog** properties.

The below actions change that state : 
**funcDialogOpen funcDialogClose**

**treeSelectorDialogOpen treeSelectorDialogClose**

The button that open and closes SideDrawer is within **< TopButtons >**. The button that opens and closes TreeSelectionDrawer is within **pages\maps\dna\persons\MapPersonToolbar**