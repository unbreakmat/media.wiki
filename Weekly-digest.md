# Changelog Weapons Vault v1.3
## Bugfixes
* HOME<br>
Shortage showed only current week items that are short. Long term rental (like machteld for example) were not showed. This is fixed in the database

* ANALYTICS<br>
Items that are kept out of the analytics: steels, ratchets, rubberen mat, safety, ladder, stelling, lijmklem

* WEEK and history<br>
This wasn't showed properly and some changes to the databse where made. Also items that are 0 in stock will be displayed ORANGE
Changes and improvements

* ORDERPICKING<br>
when choosing a client, date in and out will appear and a nice rotary slider with the percentage of picked

* LOGGING<br>
secure log in with logging of errors

* HOME<br>
Quickinput button only worked on tab keys, wich was a problem on tablets. Added support onclick events

## TO DO
* [MAJOR] PRODUCTS AND STOCK<br>
When you have an item in a previous week that was short and you buy this item in the next week, in history the shortage will 'disapear' as of the stock was high enough. New implementation of current stock and when something is bought is needed. This applies on bought, broken and in_repair

* ORDERPICKING<br>
When picking the code works "too fast" and the picked item is saved in the database but not shown in the list. Picking another product saves this (but then this product is not shown). Some adaptations on the code need to be done. Also the update of the rotary slider (doughnut) is not yet  shown, this will be fixed with the above fix.

* ANALYTICS<br>
Item per mont/year with full description of when bought, when broken and when in repair (changelog)

* HISTORY<br>
The possibility to make orders in the future (eg like in a week/2 weeks) is not implemented yet

## THE FUTURE
* PRODUCTS AND SETS<br>
The possibility of images will be considered

* FLIGHTCASE inside ORDERPICKING<br>
This will be evaluated if still a needed item

* SUBS AND HEADS<br>
This will be evaluated if still a needed item, an extra menu item could solve this

* SETTINGS<br>
Password and profile pic cant be changed for this moment, this will be evaluated

Copyright Matthi 2021
