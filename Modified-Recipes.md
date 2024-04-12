
**ModifiedRecipes**
This is used to modify a recipe that already is in the game or loaded by mods. to whatever you want to use to craft it.

![](https://i.imgur.com/9whX9Z9.jpg)

* **ItemID** is the item id of the new custom item plus it also used for the asset image should use the same name as the itemID.
* **Amountcrafted**: is the number of the custom item that is crafted when you craft it 
* **LinkeditemedID**: this is ether a real in game item or a customitem depending what you put when you craft it, it gives you that linked item .
* **Required:** is how many of the ingredient is need when crafting
* **ForceUnlockAtStart:** You can also set if this recipe should be unlocked at the start or not. Make sure you have a recipe unlocking this one.
        This is optional. For Added Recipes, this defaults to 'YES'.
* **UnlockedBy:** Set this recipe to be unlocked when any one of the items listed here gets unlocked.
        This is optional. If this is for an existing recipe, note that the original unlocks will not be affected.
**Adding Ingredients**

![](https://i.imgur.com/S7cZHE1.jpg)

* To add more you need to have the right itemid and the right formatting 
* (itemid: ; Required:1;),
* (itemid: ; Required:1;),
* (itemid: ; Required:1;),
* (itemid: ; Required:1;),
* (itemid: ; Required:1;),
* (itemid: ; Required:1;),
* (itemid: ; Required:1;); <-------- this closes the ingredients so cc3 knows it’s the last one. 
