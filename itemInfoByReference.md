Call this resource to get data of a specified item by giving a personal reference

# Call

* syntax : /item/reference/:PERSONAL_REFERENCE?token=:TOKEN
* syntax : /item/reference/:PERSONAL_REFERENCE/closed?token=:TOKEN : returns only closed items
* syntax : /item/reference/:PERSONAL_REFERENCE/open?token=:TOKEN : returns only open items
* HTTP method : GET

|Param|Type|Description|Mandatory|
|---|---|---|---|
|personal_reference|string|Your personal reference of the item|mandatory|
|token|string|secret token (see [/seller](sellerPost))|mandatory|

# Response
* [[ResponseItem]]
* format : XML

# Code example (PHP)
```
$url = 'http://rest.delcampe.net/item/reference/MyPersonalRef?token=MyPersonalToken';
$ch = curl_init();
curl_setopt ($ch, CURLOPT_URL, $url);
curl_setopt ($ch, CURLOPT_CUSTOMREQUEST, "GET");
curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
$xml_response  = curl_exec($ch);
```