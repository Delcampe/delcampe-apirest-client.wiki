Call this resource to get information about the seller linked to the given token

# Call

* syntax : /seller?token=:TOKEN
* HTTP method : GET

|Param|Type|Description|Mandatory|
|---|---|---|---|
|token|string|secret token (see [/seller](sellerPost))|mandatory|

# Response
* [[ResponseSellerGet]]
* format : XML

# Code example (PHP)
```
$url = 'https://rest.delcampe.net/seller?token=MyPersonalToken';
$ch = curl_init();
curl_setopt ($ch, CURLOPT_URL, $url);
curl_setopt ($ch, CURLOPT_CUSTOMREQUEST, "GET");
curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
$xml_response  = curl_exec($ch);
```