Call this resource to get the list of allowed reasons to close an item, used when calling DELETE [/item/1234](itemDelete).

# Call

* syntax : /item/allowedclosereasons?token=:TOKEN
* HTTP method : GET 

|Param|Type|Description|Mandatory|
|---|---|---|---|
|token|string|secret token (see [/seller](sellerPost))|mandatory|

# Response

* [[ResponseCloseItemReasons]]
* format : XML

# Code example (PHP)

    $url = 'https://rest.delcampe.net/item/allowedclosereasons?token=MyPersonalToken';
    $ch = curl_init();
    curl_setopt ($ch, CURLOPT_URL, $url);
    curl_setopt ($ch, CURLOPT_CUSTOMREQUEST, "GET");
    curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
    curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
    $xml_response  = curl_exec($ch);