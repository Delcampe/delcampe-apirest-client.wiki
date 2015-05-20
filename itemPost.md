Call this resource to add a new auction or fixed price item on the Delcampe website.

This new item will be placed in a queue and processed later.

You can place a maximum of 99 pictures for each item.

**Attention: there's no sandbox to make your tests**. The items you'll send will be seen by every Delcampe member. We encourage you thus to send your Test items in small quantity and to immediately close them when your test is done. 

# Call

* syntax : /item?token=MyPersonalToken
* HTTP method : POST

|Param|Type|Description|Mandatory|
|---|---|---|---|
|token|string|secret token|mandatory|

You can pass an array of data in the CURL command (see the PHP code hereunder);

# Response

* format : XML
* [[ResponseSimple]], giving you more information on the function call result 

# Notification

* Seller_Item_Add
* Seller_Item_Add_Error_Image 