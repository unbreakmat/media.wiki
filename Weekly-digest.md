# Changelog Weapons Vault v1.3
## Bugfixes and improvements
* [BUGFIX] [INJECTION]<br>
The code is adapted to prevent sql or XSS injection by an external partie

* CLIENTS<br>
The possibility to lookup archived clients is now possible, through magnifier you can check the ordered products

* in_repair product<br>
It is now obligatory to insert a message when an item is set to in repair (eg lamp broken, no haze, ...) in the products tab. In the analytics tab, section stock history of the item, you will find back this message 

* ANALYTICS - query<br>
Sold and broken items did not showed up correctly. This is modified in the database query (utilities are left out)
 
* ANALYTICS - year to item<br>
Statistics for each year can now be selected. Even more if you select a fixture in the dropdownlist (eg Wellfit) and you change the year, this data 
changes also!

* ANALYTICS - tooltip<br>
Tooltips are generated for the yeartotals. When hovering over a year total, a detailled popup will display.

* FLIGHTCASE inside ORDERPICKING<br>
This has been removed as of not necesairy at this moment

* TOOLTIP IMAGES<br>
Through the whole website tooltips with images of products are now shown

* PRODUCTS<br>
Images where added in the modal pop up 

* WEEK<br>
When pressed entered when the previous value was equal to the new value no data is written to the database because of the same numbers that are duplicated then. This come sin handy when a zero row is hit entered (by accident)

## TO DO
* ORDERPICKING<br>
When picking the code works "too fast" and the picked item is saved in the database but not shown in the list. Picking another product saves this (but then this product is not shown). Some adaptations on the code need to be done. Also the update of the rotary slider (doughnut) is not yet  shown, this will be fixed with the above fix.

* HISTORY<br>
The possibility to make orders in the future (eg like in a week/2 weeks) is not implemented yet

* TOOLTIPS<br>
On different places tooltips will be provided to give some extra information (eg image, bought, broken, in repair, rented, ...)

## THE FUTURE
* SETTINGS<br>
Password and profile pic cant be changed for this moment, this will be evaluated

* SUBS AND HEADS<br>
This will be evaluated if still a needed item, an extra menu item could solve this

* EXTERNAL rent<br>
The possibility to external rent an item is not yet implemented but is becoming a must

* DATATABLES<br>
When changing something to the database the datatables remain unresponsive, a new plugin has to be implemented for this

* PINPOINTING SHORTAGE<br>
The possibility to pinpoint a shortage to an external rental company with analytics

* CLIENTS<br>
if a client is deleted the according stock from a sellable object does not change with it (eg the material is still sold)

Copyright Matthi 2022
