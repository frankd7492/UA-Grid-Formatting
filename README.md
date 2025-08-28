# UA-Grid-Formatting
Takes in a list of items sent by a customer and the user's item list, then calculates the needs by case quantity for each warehouse for the user. Minor manual calculations needed for the items measured by weight

The user needs to determine the items from the first page of the sent file that are regionally based. Create a new sheet with the first row being: 
Part
01
03
and the columns being the part numbers and the values of each for each of the branches, 01, and 03. 
The user then saves this file and uploads it along with their own item list which should contain the columns:
Item #
Case Pack
Extended Casepack

The output file will have a few tables, one of them being a table that has all of the items that are measured by weight with their case quantity included. An extended case quantity of "2/5 LB" should be read as "2 packs of 5 lb per case," so 
if this item has a demand of 800 oz, it would be 5 cases.

All items in the final list are split 50/50 per warehouse except for the regionally demanded items, those demands are divvied up first, the remainder is split 50/50. This can be edited here:

# The 50/50 split of the residual quantity is calculated here:
ws["Residual"]      = ws["TotalQty"] - (ws["Explicit_01"] + ws["Explicit_03"])
ws["Qty_01_Final"]  = ws["Explicit_01"] + ws["Residual"] / 2.0
ws["Qty_03_Final"]  = ws["Explicit_03"] + ws["Residual"] / 2.0



The final quantities table will pull the values from the table where the by weight items are calculated.
