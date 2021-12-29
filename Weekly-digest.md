# Changelog Weapons Vault v1.3
## Bugfixes
* HOME
Shortage showed only current week items that are short. Long term rental (like machteld for exmaple) were not showed. This is fixed in the database
<br>
* ANALYTICS
Items that are kept out of the analytics: steels, ratchets, rubberen mat, safety, ladder, stelling, lijmklem
<br>
* WEEK and history
This wasn't showed properly and some changes to the databse where made. Also items that are 0 in stock will be displayed ORANGE
Changes and improvements
<br>
* ORDERPICKING
when choosing a client, date in and out will appear and a nice rotary slider with the percentage of picked
* LOGGING
<br>
secure log in with logging of errors
* HOME
Quickinput button only worked on tab keys, wich was a problem on tablets. Added support onclick events
<br>
##TO DO
* [MAJOR] PRODUCTS AND STOCK
When you have an item in a previous week that was short and you buy this item in the next week, in history the shortage will 'disapear' as of the stock was high enough. New implementation of current stock and when something is bought is needed. This applies on bought, broken and in_repair
<br>
* ORDERPICKING
When picking the code works "too fast" and the picked item is saved in the database but not shown in the list. Picking another product saves this (but then this product is not shown). Some adaptations on the code need to be done. Also the update of the rotary slider (doughnut) is not yet  shown, this will be fixed with the above fix.
<br>
* ANALYTICS
Item per mont/year with full description of when bought, when broken and when in repair (changelog)
<br>
* HISTORY
The possibility to make orders in the future (eg like in a week/2 weeks) is not implemented yet
<br>
## THE FUTURE
* PRODUCTS AND SETS
The possibility of images will be considered
* FLIGHTCASE inside ORDERPICKING
This will be evaluated if still a needed item
* SUBS AND HEADS
This will be evaluated if still a needed item, an extra menu item could solve this
* SETTINGS
Password and profile pic cant be changed for this moment, this will be evaluated

Copyright Matthi 2021
