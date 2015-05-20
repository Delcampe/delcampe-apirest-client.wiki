# Add an item for sale #

* Choose the parameter values in order to add an item.
    * Choose a category : you can retrieve the category list [/category](Category)

* Send your item
    * [/item](ItemPost)

Now, your item is in a queue. It will be added on the Delcampe's website soon. You will be informed by the Delcampe service when your item will be processed and added on the marketplace.

  * [Notifications Seller_Item_Add](Notifications_Seller_Item_Add)

So, check how to [Manage the notifications parameters](CommonProcess#Manage_my_notifications_parameters.md)

# How to retrieve an item previously added on the website? #

> With [/item](ItemPost.md) you can provide a personal\_reference. This reference is provided in the Notifications [Seller\_Item\_Add](Notifications#Seller_Item_Add.md). As the id of the item is also provided, you can now merge this info.

If you miss it, you can search for it with [/item/auction/closed](ItemAuctionClosed.md), [/item/fixedprice/closed](ItemFixedPriceClosed.md), [/item/auction/opened](ItemAuctionOpened.md), [/item/fixedprice/opened](ItemFixedPriceOpened.md)

# My item is online but I want to make a change on it #

  * Call [/item/1234](ItemPut.md) with PUT request method to modify some fields. Be carefull : some fields cannot be changed if a first bid has been made .

# There is a bid on my auction #

When it happens, a notification ["Seller\_Item\_FirstBid"](Notifications#Seller_Item_FirstBid.md) is sent to you by the Delcampe Service. It's important for you to catch it and process it on your side if your item is alread on sale on another place than the Delcampe Website. Indeed, as you have a bidder, you have a potential winner, and you cannot withdraw your item.

If you cannot manage this feedback you must leave the exclusive sale of that object to Delcampe.

# End of a fixed price sale #

It is the easiest situation, a member of Delcampe website has accepted your price, the service sends you a notification ["Seller\_Item\_Close\_Sold"](Notifications#Seller_Item_Close_Sold.md)

You can use the API to retrieve the list of all your sold items [/item/fixedprice/closed/sold](ItemFixedPriceClosedSold.md)

# Manage my notifications parameters #

There are many notification types. You can retrieve the full list with [/notification](Notification.md).

These notifications are sent by email and/or by curl.

If you decide to use the API to manage your sales, the curl notification is the best way to handle feedbacks.

The most common and easiest use is to set the URL when the Service should send these notifications.
If you also want to receive notifications by mail, please choose a different email address than the one used in your seller's account. You can do it by using [/notification/settings](NotificationSettingsPost.md)

Note also : the recipient is defined by the notification settings of the owner of the items, this is not based on the sender

As the email address is a preconfigured target, the owner will receive an email for each item sent for instance.

# How to choose a Delcampe Category for my items? #

Like on the website, items should be linked to a category. In your item data to be sent you need to provide a valid category id. To know the list you can call [/category](Category.md) which returns a list of [ResponseCategory](Category#Response.md)