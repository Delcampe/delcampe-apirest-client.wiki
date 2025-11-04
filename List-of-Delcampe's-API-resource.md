|Resources|HTTPS Methods|Description|
|---|---|---|
|[/bill/1234](billGet)|GET|Call this resource to get data on a specified bill|
|[/bill/1234/trackings](billTrackingsGet)|GET|Call this resource to get trackings on a specified bill|
|[/bill/1234/trackings](billTrackingsPost)|POST|Call this resource to add tracking on a specified bill|
|[/bill/1234/trackings/send](billTrackingsPut)|PUT|Call this resource to edit tracking on a specified bill|
|[/bill/1234/trackings/send](billTrackingsDelete)|DELETE|Call this resource to delete tracking on a specified bill|
|[/category](category)|GET|Call this resource to get the list of Delcampe's categories|
|[/delivery-services](delivery-services)|GET|Call this resource to get the list of Delcampe's delivery services|
|[/item](itemPost)|POST|Call this resource to add a new auction or fixed price item on the Delcampe website.|
|[/item/rate-limit](itemRateLimit)|GET|Call this resource to get your limit current count|
|[/item/1234](itemGet)|GET|Call this resource to get data on a specified item|
|[/item/1234](itemPut)|PUT|Call this resource to update an existing item or to restart a closed item|
|[/item/1234](itemDelete)|DELETE|Call this resource to close an item on the Delcampe website|
|[/item/allowedclosereasons](Allowed-Close-Item-Reasons)|GET|Call this resource to get the list of allowed reasons to close an item|
|[/item/opened](itemOpened)|GET|Call this resource to get the list of open items.|
|[/item/closed](itemClosed)|GET|Call this resource to get the list of closed items.|
|[/item/sold](itemSold)|GET|Call this resource to get the list of sold items.|
|[/item/auction/opened](itemAuctionOpened)|GET|Call this resource to get the list of open auction items.|
|[/item/auction/closed](itemAuctionClosed)|GET|Call this resource to get the list of unsold closed auction items.|
|[/item/auction/closed/sold](itemAuctionClosedSold)|GET|Call this resource to get the list of sold closed auction items.|
|[/item/fixedprice/opened](itemFixedPriceOpened)|GET|Call this resource to get the list of open fixed price items|
|[/item/fixedprice/closed](itemFixedPriceClosed)|GET|Call this resource to get the list of unsold closed fixed price items.|
|[/item/fixedprice/closed/sold](itemFixedPriceClosedSold)|GET|Call this resource to get the list of sold fixed price items.|
|[/item/bulk](itemBulk)|POST|Call this resource to add multiple auction items on the Delcampe website at once.|
|[item/1234/buyer](buyerInfo)|GET|Call this ressource to get the data of one of your buyers|
|[item/1234/buyer/rating](setBuyerRating)|POST|Call this ressource to give a feedback to one of your buyers|
|[/item/reference/MyPersonalReference](itemInfoByReference)|GET|Call this resource to get data on a specified item, giving a personal reference|
|[/notification](notification)|GET|Call this resource to get a list of available notifications.|
|[/notification/1234](notificationPut)|PUT|Call this resource to change the status (on/off) of a specific notification|
|[/notification/1234](notificationDelete)|DELETE|Call this resource to remove a specific notification|
|[/notification/settings](notificationSettingsGet)|GET|Call this resource to get your notifications settings.|
|[/notification/settings](notificationSettingsPost)|POST|Call this resource to add a new notification destination for a specific notification type.|
|[/notification/logs](notificationLogs)|GET|Call this resource to get all the notification logs sent to your server.|
|[/salesConditions](salesConditions)|GET|Call this resource to verify that your settings are set to be able to post items for sale|
|[/seller](sellerGet)|GET|Call this resource to get the ID of the seller linked to the given token|
|[/seller](sellerPost)|POST|Call this resource to authenticate yourself and get a personal token|
|[/shippingConditions](shippingConditions)|GET|Call this resource to get your textual shipping conditions|
|[/shippingModels](shippingModelsGet)|GET|Call this resource to get your shipping models|
|[/time](time)|GET|Call this resource to get Delcampe's server time|