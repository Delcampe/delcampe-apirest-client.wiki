Call this resource to get the list of Delcampe's categories you can use in [/bill/{id}/tracking](billTrackingPost).

# Call

* syntax : /delivery-services?token=:TOKEN
* HTTP method : GET 

|Param|Type|Description|Mandatory|
|---|---|---|---|
|token|string|secret token (see [/seller](sellerPost))|mandatory|

# Response

* [[ResponseDeliveryService]]
* format : XML

# Code example (PHP)

    $url = 'https://rest.delcampe.net/delivery-services?token=MyPersonalToken';
    $ch = curl_init();
    curl_setopt ($ch, CURLOPT_URL, $url);
    curl_setopt ($ch, CURLOPT_CUSTOMREQUEST, "GET");
    curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
    curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
    $xml_response  = curl_exec($ch);
