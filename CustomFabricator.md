**CustomFabricator**
Takes everything you can do in custom craft 2 and puts in it its own custom fabricator that can also have custom colors on the fabricator.

# Custom Fabricator#
# Check the OriginalRecipes folder for pda Locations for your Custom Fabricator. #

![](https://i.yourimageshare.com/XD2vMaUbZI.webp)

* **Allowinbase:** this will allow the custom fabricator to be built in a base if  you put a yes , if you put a no I can't be built in the base.
* **Allowincyclop:** this will allow the custom fabricator to be built in a cyclops if  you put a yes , if you put a no I can't be built in the cyclops.
* **Model:** defines what in game model the fabricator will use Example : workbench , fabricator, or moonpool 
* **ItemID:** this is the ITEMID of the custom fabricator and it's also the name  for the beginning of the path .
* **Pdagroup:** This sets where the fabricator will be located in the PDA. The PdaGroup values can be found in OriginalRecipes files. 
* **pdaCategory:** This sets where the fabricator will be located in the PDA. The PdaCategory values can be found in OriginalRecipes files
* **ColorTint:** (1, 0, 0, 1); used to change the color of your fabricator.

* **CustomCraftingTabs:** this is where you set up your tabs for your custom items . 
Parent , Child , sub child. **Example** Parent TESTTAB CHILD TAB SUBCHILD T so testtab would go first and then tab would go second and then T would go last. *

* **What can go in a custom fabricator?**
 Everything to be added to the custom fabricator's crafting tree must be specified as a list inside the custom fabricator entry.
    Every entry will still need to specify a full path that includes the new fabricator as the starting point for the path.
    The lists you can add are as follows.
       CustomCraftingTabs: List of crafting tabs to be added to the custom fabricator.
   *     AddedRecipes: List of added recipes for the custom fabricator.
   *     AliasRecipes: List of alias recipes for the custom fabricator.
   *     MovedRecipes: List of moved recipes for the custom fabricator.
   *     CustomFoods: List of custom foods for the custom fabricator. 
