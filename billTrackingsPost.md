Call this resource to add a new tracking on an existing bill.

# Call

* syntax : /bill/:ID/trackings?token=:TOKEN
* HTTP method : POST

|Param|Type|Description|Mandatory|
|---|---|---|---|
|id|int|id of the bill|mandatory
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
        'tracking_number' => '12345',
        'tracking_type' => 'send', // Allowed values: 'send' or 'return'
    );

    //RESOURCE CALL WITH POST METHOD
    $url = 'https://rest.delcampe.net/bill/1234/trackings?token=MyPersonalToken';
    $ch = curl_init();
    curl_setopt ($ch, CURLOPT_URL, $url);
    curl_setopt ($ch, CURLOPT_POST, true);
    curl_setopt ($ch, CURLOPT_POSTFIELDS, http_build_query($postData) );
    curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
    curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
    $xml_response = curl_exec($ch);
