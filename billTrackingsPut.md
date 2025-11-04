Call this resource to edit tracking on an existing bill.

# Call

* syntax : /bill/:ID/trackings/:TYPE?token=:TOKEN
* HTTP method : POST

|Param|Type|Description|Mandatory|
|---|---|---|---|
|id|int|id of the bill|mandatory
|type|string|type of the tracking (send or return)|mandatory
|token|string|secret token (see [/seller](sellerPost))|mandatory|
|data*|array|Array containing the data needed to give a feedback.|mandatory|

*: in order to send the data, see PHP code example hereunder

# Response

* [[ResponseTrackingBill]]
* format : XML
* headers:
  * X-RateLimit-Remaining (remaining count available until reset)
  * X-RateLimit-Reset (reset timestamp indicator)
  * X-RateLimit-Limit (user rate total limitation by 24h)

# Code example (PHP)

    $postData = array(
        'delivery_service' => 'bpost',
        'tracking_number' => '456789',
    );

    //RESOURCE CALL WITH POST METHOD
    $url = 'https://rest.delcampe.net/bill/1234/trackings/send?token=MyPersonalToken';
    $ch = curl_init();
    curl_setopt ($ch, CURLOPT_URL, $url);
    curl_setopt ($ch, CURLOPT_POSTFIELDS, http_build_query($postData) );
    curl_setopt ($ch, CURLOPT_CUSTOMREQUEST, "PUT");
    curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
    curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
    $xml_response = curl_exec($ch);
