# Changelog Weapons Vault v1.3
## Bugfixes and improvements
* [MAJOR] PRODUCTS AND STOCK<br>
When you have an item in a previous week that was short and you buy this item in the next week, in history the shortage will 'disapear' as of the stock was high enough. New implementation of current stock and when something is bought is has been implemented. This applies on bought, broken and in_repair

* ANALYTICS<br>
Item per year with a full description of when bought, when broken, when in repair, how much rented with min max and avg. (changelog). Also a graph is added. 

* PRODUCTS AND SETS<br>
The possibility of images is implemented in productsn shortage, week, orderpicking and history

* SUBS AND HEADS<br>
The extra menu item is provided buth no code is written for it yet

* SELLABLE object<br>
The code now supports the action of marking a product as sellable eg confettishooter, expotapijt. When orderpicking the value goes from the bought amount(todo)!

* HISTORY<br>
It is now possible to get a pdf file from a certain week in the history tab

## TO DO
* ORDERPICKING<br>
When picking the code works "too fast" and the picked item is saved in the database but not shown in the list. Picking another product saves this (but then this product is not shown). Some adaptations on the code need to be done. Also the update of the rotary slider (doughnut) is not yet  shown, this will be fixed with the above fix.

* HISTORY<br>
The possibility to make orders in the future (eg like in a week/2 weeks) is not implemented yet

* TOOLTIPS<br>
On different places tooltips will be provided to give some extra information (eg image, bought, broken, in repair, rented, ...)

## THE FUTURE
* FLIGHTCASE inside ORDERPICKING<br>
This will be evaluated if still a needed item

* SETTINGS<br>
Password and profile pic cant be changed for this moment, this will be evaluated

* SUBS AND HEADS<br>
This will be evaluated if still a needed item, an extra menu item could solve this

* EXTERNAL rent<br>
The possibility to external rent an item is not yet implemented but is becoming a must

* CLIENTS<br>
The possibility to lookup archived clients and their ordered products

* ANALYTICS<br>
The possibility to look up different years is to be considered

* DATATABLES<br>
When changing something to the database the datatables remain unresponsive, a new plugin has to be implemented for this

* PINPOINTING SHORTAGE<br>
The possibility to pinpoint a shortage to an external rental company with analytics

* HISTORY<br>
The possibility to look up a previous year


Copyright Matthi 2022
