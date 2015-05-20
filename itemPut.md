Call this resource to update an existing item. If you update the images of an item, all existing images of this item will be lost and replaced by the new ones.

You can also call this resource to restart a non sold closed item. 

# Call

* syntax : /item/:id?token=MyPersonalToken
* HTTP method : PUT 

|parameter|type|description|mandatory|
|---|---|---|---|
|ID|int|id of the item you want to update or restart|mandatory|
|token|string|secret token (see [/seller](sellerPost))|mandatory|

# Response

* format : XML
* [[ResponseSimple]], gives you more information on the resource call result

# Notification

* [[Seller_Item_Update]]