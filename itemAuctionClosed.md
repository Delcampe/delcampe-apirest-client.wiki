Call this resource to get the list of unsold closed auction items.

If you want, you can pass, after your token, two more parameters. Those 2 parameters will be used, on our side, in a LIMIT x,y SQL statement.

# Call

  * syntax : /item/auction/closed?token=:TOKEN&startingItem=:START&numberOfItems=:LIMIT&order=:ORDER
  * HTTP method : GET

|Param|Type|Description|Mandatory|
|---|---|---|---|
|token|string|secret token (see [/seller](sellerPost))|mandatory|
|start|string|the first item you want to be returned|optional|
|limit|string|the number of items you want to be returned|optional|
|start|order|'asc' : returns the items in ascending order; 'desc' : returns the items in descending order|optional|

* examples
    * /item/auction/closed?token=MyPersonalToken&startingItem=0&numberOfItems=100 : returns the first 100 items.
    * /item/auction/closed?token=MyPersonalToken&startingItem=100&numberOfItems=500 : returns 500 items, beginning at the hundredth item.

# Response
* ResponseItem
* format : XML

# Code example (PHP)

```
$url = 'http://rest.delcampe.net/item/auction/closed?token=MyPersonalToken';
$ch = curl_init();
curl_setopt ($ch, CURLOPT_URL, $url);
curl_setopt ($ch, CURLOPT_CUSTOMREQUEST, "GET");
curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
$xml_response  = curl_exec($ch);
```