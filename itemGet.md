Call this resource to get data on a specified item

# Call

* syntax : /item/:ID?token=:TOKEN
* HTTP method : GET 

|Param|Type|Description|Mandatory|
|---|---|---|---|
|id|int|id of the item|mandatory
|token|string|secret token (see [/seller](sellerPost))|mandatory|

# Response

* format : XML
* [[ResponseItem]], gives you complete data on the specified item 

# Code example (PHP)

    $url = 'http://rest.delcampe.net/item/1234?token=MyPersonalToken';
    $ch = curl_init();
    curl_setopt ($ch, CURLOPT_URL, $url);
    curl_setopt ($ch, CURLOPT_CUSTOMREQUEST, "GET");
    curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
    curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
    $xml_response  = curl_exec($ch);