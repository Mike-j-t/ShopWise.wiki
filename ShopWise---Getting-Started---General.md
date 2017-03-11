# ShopWise Getting Started - General #

**ShopWise** is an Android Shopping List App designed for use on tablets. This guide discusses general aspects of ShopWise.


## ShopWise Terminology ##
1. **SHOPS**
 - **Shops** are places where products are purchased.
2. **AISLES**
 - **Aisles** are locations within a shop where the products are located.
3. **PRODUTCS**
 - **Products** are the items that are purchased. It should be noted that a product could be found in a number of shops.
4. **STOCK**
 - **Stock** is used to represent what can be purchased from an **Aisle** in a **Shop**. Rather than it representing the quantity held by the shop, it represents that normally, that product can be found at the Shop/Aisle and placed into the shopping basket.
 -  As such **Stock** is a unique combination of **Product** and **Aisle** and **Shop**.
5. **STORAGE**
 - **Storage** is the location, normally at home, where the products purchased are placed.
 - e.g. Cheese may be stored in the Fridge, Tins may be stored in the pantry.
 - A **Product** requires a single **Storage** location.
6. **ORDER**
 - **Order** has two uses, the order in which items are displayed and also the act of placing an order for the purchase of a product. More Speficically:
 - **Shops**, **Aisles**, **Storage**, **Products** and **Stock** have an **Order** field that is used to specify the order in which they are displayed in either the **Shopping List** or the **Check List**,
 -  Whilst **ORDER** allows **Stock** to be added to the **Shopping List**.
7. **CHECKLIST**
 - **Checklist** is a list of **Stock** and expected/required quantities that is used to check against what you actually have allowing products to be **"Ordered"** and thus added to the **Shopping List**.
 - The **Check List** is sorted according to **Storage Order** and the **Product Order**, it should be noted
 - **Order** would be used in an ad-hoc way, whilst the **Checklist** would be used on a regular basis before doing the **Shopping**.
 - The **Order List** is initially sorted acording to the **Product's name** (***sorting lists*** id covered subsequently).
 - The expceted use is to type part of the required **Product name** into the filter (***filters*** are covered subsequently).
 - Stock can be added to, or removed from, the **Shopping List**.
8. **SHOPPING**
 - **Shopping** is a list of the **Stock** to be purchased sorted according to **Shop Order**, **Aisle Order** and **Product Order**.
 - From the **Shopping list** you can "purchase" an item, adjust aspects (e.g. change how many to purchase, the cost or even the name of the product), or delete the item from the shopping list.
9. **RULES**
 - **Rules** can be created to simply adding orders to the **Shopping List** on a regular basis. A **Rule** can be fully automated or prompted, the latter allowing the order to be skipped.
 - **Rules** have two values that control the frequency, the **Period** and a **Multiplier**.
 - **PERIOD**
 - Period is selected from a list, of DAYS, WEEKS, FORTNIGHTS, MONTHS, QUARTERS or YEARS.
 - Multiplier is a number that specifies how many **Periods** between additions.
 - e.g. a **Period** of **DAYS** and a **Multiplier** of **3** eqautes to *every 3 Days*.
 - Note that **Months** and **Quarters** may be a little confsuing if the starting date is the 29th-31st, due to the varyiong number of days in months.
10. **TOOLS**
 - **Tools** are features that have some value but indirectly affect the creation of the **Shopping List**.

## ShopWise Buttons ##

**ShopWise** makes frequent use of **Buttons** to initiate actions. You **Click** on, or **Touch** a **Button** (as if pressing it) to initiate the respective action. 

The List of Terms above correspond to the **Buttons** for actions available from the **Main Display** (the initial display shown when **ShopWise** is started. Note that the available **Buttons** depend upon what can be done, so that at first the number of **Buttons** is limited.
 - Initially only **SHOPS**, **STORAGE** and **TOOLS** buttons are available.
 - When at least one **Shop** exists, the **AISLES** button is available.
 - When at least one **Storage** exists, the **PRODUCTS** button is available.
 - When at least one **Product**  and at least one **Aisle** exist, the **STOCK** button is available.
 - When at least one **Stock** exists, the **ORDER**, **CHECKLIST**, **SHOPPING** and **RULES** buttons are available.

### The DONE Button ###
All displays, with the excpetion of the **Main Display** will have a **DONE** button. This is used to finish using that action/display and return to the previous **Display**.

### The SAVE Button ###
When adding or editing an item the **SAVE** button is what actually causes the data to be saved. If it isn't used then using the **DONE** button will return without saving data. A message will always be displayed when using the **SAVE** button. If the message text is green, then the data will have been saved. If the message text is yellow then an error was detected and the data will not have been saved. The message should explian the issue.

Note! some/most buttons in lists automatically save data e.g. **BOUGHT** in the **Shopping List**, **ADD** in **ORDER** and **CHECKLIST**.

## Lists ##
Most Displays display a list e.g. **SHOPS** has display that lists all the current **Shops** (**AISLES** the current Aisles and so on).

- With the exception of **CHECKLIST** and **SHOPPING** the list can be sorted by clicking on the list's Heading. 
 - If the list is not currently sorted according to the heading then the list will be sorted according to that heading in ascending order.
 - If the list is already sorted according to that heading then the sort order will be toggled from ascending to descending or from descending to ascending.
 - **CHECKLIST** and **SHOPPING** orders are unchangable due to the nature of their use.

### Lists - Two Main Types Clickable and non-Clickable ###
There are two main sets/groups of lists, those for adding, editing or deleting the core data (**SHOPS**, **AISLES**, **STORAGE**, **PRODUCTS** and **RULES**) and those for managing the data at a more intricate level (**ORDER**, **CHECKLIST**, **SHOPPING** and **TOOLS**) and secondary lists (covered subsequently).

- The former (**SHOPS**, **AISLES**, **STORAGE**, **PRODUCTS** and **RULES**) are clickable. That is an item in the list can be clicked or long clicked (touched or a sustained click for a few sceonds) and actions taken.
- Actions are not directly taken though. A dialog (intermediate display) will appear allowing a number of actions to be taken by clicking the appropriate word.
- Both Click and LongClick dialogs will have **CANCEL**. Clicking this will return to the List, doing nothing.
- Click will allow the Item to be **Edited**, and with the exception of **STORAGE** and **STOCK**, if **Stocking** is possible it will have a **STOCK** option.
 - **EDIT** will allow the item to be edited (the same display as per ADD but populated)
 - **STOCK** will allow the **Stocking** based upon the current item.
- LongClick will allow deletion of the Item.
 - Note! **STORAGE** will not show the **Dialog** if any **Products** are assigned to the **Storage** item. Instead a message is display saying that the **Storage** item cannot be deleted, as it is not empty.
- The **Dialogs** display pertinent information (Long Click will list underlying deletions).

#### Secondary Lists ####
A secondary list is a list shown in Add or Edit displays. e.g. If you select the **SHOPS** option then the list of **Shops** is the primary list which is clickinge. If you select **ADD** or if you click a **Shop** and select **Edit** then the **Shops** listed is considered a *secondary list*.
- Making secondary lists non-clickable avoids confusion and potnetial issues.

**Non-Clickable lists** will have no unmderlying options and thus clicking or long clicking them results in nothing being done.








