Call this resource to get data on a specified bill

# Call

* syntax : /bill/:ID?token=:TOKEN
* HTTP method : GET 

|Param|Type|Description|Mandatory|
|---|---|---|---|
|id|int|id of the bill|mandatory
|token|string|secret token (see [/seller](sellerPost))|mandatory|

# Response

* [[ResponseBill]]
* format : XML

# Code example (PHP)

    $url = 'https://rest.delcampe.net/bill/1234?token=MyPersonalToken';
    $ch = curl_init();
    curl_setopt ($ch, CURLOPT_URL, $url);
    curl_setopt ($ch, CURLOPT_CUSTOMREQUEST, "GET");
    curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
    curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
    $xml_response  = curl_exec($ch);