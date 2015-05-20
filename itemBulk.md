Call this resource to add multiple auction items on the Delcampe website at once.

You can place a maximum of 99 pictures for each item.

You can send a maximum of 1000 items at once.

The new items will be placed in a queue and processed later.

**Attention: there's no sandbox to make your tests**. The items you'll send will be seen by every Delcampe member. We encourage you thus to send your Test items in small quantity and to immediately close them when your test is done. 

# Call

* syntax : /item/bulk?token=MyPersonalToken
* HTTP method : POST

|Param|Type|Description|Mandatory|
|---|---|---|---|
|token|string|secret token|mandatory|
|data*|array|containing the data needed to create an item|mandatory|

*: in order to send the data, see PHP code example hereunder

# Response

* format : XML
* [[ResponseSimple]], giving you more information on the function call result 

# Notification

* Seller_Item_Add