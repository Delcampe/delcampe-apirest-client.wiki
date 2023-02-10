Call this resource to get current add item rate limit count

# Call

* syntax : /item/rate-limit?token=:TOKEN
* HTTP method : GET 

|Param|Type|Description|Mandatory|
|---|---|---|---|
|token|string|secret token (see [/seller](sellerPost))|mandatory|

# Response
```xml
<body>
    <rate_limit>
        <count>123</count>
        <renew_date>2023-02-10 10:00:00</renew_date>
    </rate_limit>
</body>
```
# Code example (PHP)

    $url = 'https://rest.delcampe.net/item/rate-limit?token=MyPersonalToken';
    $ch = curl_init();
    curl_setopt ($ch, CURLOPT_URL, $url);
    curl_setopt ($ch, CURLOPT_CUSTOMREQUEST, "GET");
    curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
    curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
    $xml_response  = curl_exec($ch);