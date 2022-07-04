


**MovedRecipes**
This is used to move recipes to a different fabricator or disable the select recipe  

Example 1 Hide a recipe
![](https://i.imgur.com/qJtqxfb.jpg)
Example 2 Move a recipe to a new location 
![](https://i.imgur.com/HKBrlaa.jpg)
Example 3 Copy a recipe to a second location 
![](https://i.imgur.com/7XGQsSS.jpg)

* **ItemID** is the item id of the item plus it also used for the asset image (should use the same name as the itemID).
* **OldPath** : this is the path you're trying to hide, move, or copy from is originally located in the fabricator.
* **NewPath** : this is the path where you want the recipe to be moved or copied to,
* **Copied** : When YES, the crafting recipe will be added to the new path while leaving the old one untouched. (Cannot combine with `Hidden`.
* **Hidden**: When set to YES, the crafting recipe will be removed from the `OldPath` (Cannot combine with `Copied` or `NewPath`).

* **Note**: getting any of the Paths wrong can leave the fabricator you're trying to modify complete unusable.  
