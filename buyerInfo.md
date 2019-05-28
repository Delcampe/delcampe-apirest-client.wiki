Call this function to get the data of one of your buyers.

# Call

* syntax : item/:ID/buyer?token=:TOKEN
* HTTP method : GET 

|Param|Type|Description|Mandatory|
|---|---|---|---|
|id|int|item ID|mandatory|
|token|string|secret token (see [/seller](sellerPost))|mandatory|

# Response

* [[ResponseBuyer]]
* format : XML

# Code example (PHP)

    $url = 'https://rest.delcampe.net/item/1234/buyer?token=MyPersonalToken';
    $ch = curl_init();
    curl_setopt ($ch, CURLOPT_URL, $url);
    curl_setopt ($ch, CURLOPT_CUSTOMREQUEST, "GET");
    curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
    curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
    $xml_response  = curl_exec($ch);