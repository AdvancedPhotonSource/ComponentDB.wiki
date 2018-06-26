The python API allows a user to programmatically interact with CDB using python. 

# Assigning Locations to inventory items 
In order to assign a location to an inventory item you will first need to gather some information. First you need to know the ids of item and location item. Second will be using those ids to assign the location to an inventory item.
## Getting the ID of location
* First Way (Using the portal):
  * Navigate to https://cdbhost/cdb/views/itemDomainLocation/list
  * Click on the wrench button on the top right of the list table 
  * Expand extra information columns and select Display Id
  * You can now see the id of each location item
* Second Way (API browse the hierarchy)
  * ```python 
itemRestApi.getLocationTopLevelItems()
```
    * This will give you all the location that do not have a parent
  * Now to go lower in the hierarchy
  * result = itemRestApi.getItemElementsForItem(3)
  * Elements may contain a contained item
    * one of the elements is a 'self element' it will not have a contained item, it holds information about the parent item. 
    * result[1]['containedItem']
    * The contained item is the child location
  * You can keep going down the hierarchy as needed.
* Third way (get all items):
  * locationItems = itemRestApi.getLocationItems()
  * The problem is that the hierarchy is unknown when fetching the complete list. Items with names such as shelf 3 may be to generic to know where shelf 3 actually is. However you can also get parent item of the item to get a better idea of its hierarchy
    * Ex: itemRestApi.getParentItems(1114)

## Adding the location relationship
```python
inventoryItemId=2242
locationItemId=1114
itemRestApi.addItemRelationship(inventoryItemId, locationItemId, 'Location', relationshipDetails='Optional Location details can be specified as well')
```
