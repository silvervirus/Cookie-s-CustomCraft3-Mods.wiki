**how to find the your logs**
--
**Bepinex**
![](https://i.yourimageshare.com/8cDCZGBsQs.webp)
--
**LogOutPut.log**
![](https://i.yourimageshare.com/ynIc6KU4rm.webp)
--
**The log**
  when you having errors in your customcraft3 mod items not showing up or tabs not there, and items not moving or being hidden. the logs can help you understand what the problem is most of the time. 

--

**Example 1 Missing hashtag (closing comment block)** 

![](https://i.imgur.com/P2MezKi.jpg)

---

**Example 2 log error** 

![](https://i.imgur.com/DEINb7T.jpg)

---

**example 3 the fix** 

![](https://i.imgur.com/Dc2S1Pj.jpg)

---

**example 4 Wrong path**

![](https://i.imgur.com/vAk6aB1.jpg)

---

**Example 5 no error in log**

![](https://i.imgur.com/HDfaOaY.jpg)

---

**example 6 correcting the path**

![](https://i.imgur.com/t06FS6g.jpg)

---

**example 7 wrong ItemidID**

![](https://i.imgur.com/0H3yZ3K.jpg)

---

**example 8 wrong ItemidID message** 

![](https://i.imgur.com/pIujEhc.jpg)

---

**example 9 missing closing semicolon** 

![](https://i.imgur.com/P1Dl162.jpg)

---

**example 10 message in logs** 

![](https://i.imgur.com/Q90by7A.jpg)

---

**example 11 fix for missing semicolon** 

![](https://i.imgur.com/1DXkWkv.jpg)
---
**example 11 Message in Log **
---
`reported: Unknown key value: 'Hieght'`
`Current text in buffer: Hieght:1`
---
**example 11 fix for misspelling** 
---
`Change Hieght to Height`

** example 12 Fix Missing Closing Semicolon **
---
** example 12 message in Log **
---
[Warning:CustomCraft3] File 'CustomTabs.txt' was parsed but no entries were found
[Warning:CustomCraft3] File 'ShallowsSalad.txt' was parsed but no entries were found
---
** example 12 fix for error **
---
** Add a SemiColon **
---
`CustomCraftingTabs: `
`(`
    `TabID: Salads;` <--- is the Sprite name as well so you need a Salads.png in the assets folder. 
    `DisplayName: "Alterra Sanctioned Salads";`
    `SpriteItemID: ShallowsSalad;`
    `ParentTabPath: Fabricator/Survival;`
`); <---- this closes the File and should now load`
---
`CustomFoods:`
`(`
    `ItemID: ShallowsSalad;`
    `DecayRateMod: 0; `
    `DisplayName: "Shallows Salad";`
    `Tooltip: "A salad made from a variety of flora found in the safe shallows.";`
    `AmountCrafted: 1;`
    `Ingredients: `
    `(`
        `ItemID: PurpleTentacleSeed;`
        `Required: 1;`
    `),`
    `(`
        `ItemID: PurpleFanSeed;`
        `Required: 1;`
    `),`
    `(`
        `ItemID: BluePalmSeed;`
        `Required: 1;`
    `);`
    `Path: Fabricator/Survival/Salads;`
    `FoodValue:25;`
    `WaterValue:15;`
    `ForceUnlockAtStart: NO;`

`); <--- same add the semicolon and it should load`


 