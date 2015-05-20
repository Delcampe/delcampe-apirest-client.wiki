Call this resource to close an item on the Delcampe website. You cannot close an auction item when there's a bid on it. You have to specify the reason of the closure by selecting one of the valid reasons.

This resource call will be placed in a queue and processed later. 

# Call

* syntax : /item/:ID?token=:TOKEN&reason=:REASON&priority=:PRIORITY
* HTTP method : DELETE 

|Parameter|Type|Description|Mandatory|
|---|---|---|---|
|id|int|id of the item you want to close|mandatory|
|token|string|secret token (see [/seller](sellerPost))|mandatory|
|reason|string|reason why you want to close the item. Call /item/allowedclosereasons to get a list of valid reasons|optional|
|priority|int|if you need to close immediately an item on Delcampe website, use priority = 1, else use priority = 0 (or let it blank) |optional|

# Response

* Format : XML
* ResponseSimple, gives you more information on the resource call result 

# Notification

* [[Seller_Item_Close_Manually]]

# Example (PHP)

    //RESOURCE CALL WITH DELETE METHOD
    $url = 'http://rest.delcampe.net/item/1234?token=MyPersonalToken&reason=TestReason';
    $ch = curl_init();
    curl_setopt ($ch, CURLOPT_URL, $url);
    curl_setopt ($ch, CURLOPT_CUSTOMREQUEST, "DELETE");
    curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
    curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
    $xml_response  = curl_exec($ch);