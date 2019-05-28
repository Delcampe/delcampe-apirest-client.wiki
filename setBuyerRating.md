Call this ressource to give a feedback to one of your buyers

# Call

* syntax : item/:id/buyer/rating?token=:TOKEN
* HTTP method : POST

|Param|Type|Description|Mandatory|
|---|---|---|---|
|token|string|secret token (see [/seller](sellerPost))|mandatory|
|data*|array|Array containing the data needed to give a feedback.|mandatory|

*: in order to send parameters, see PHP code example hereunder

# Response
* [[ResponseSimple]]
* format : XML

# Code example (PHP)
```
//RESOURCE CALL WITH POST METHOD
$postData = array(
   'ratingValue' => '50',
   'comment'     => 'my comment'
);

$url = 'https://rest.delcampe.net/item/1234/buyer/rating?token=MyPersonalToken';
$ch = curl_init();
curl_setopt ($ch, CURLOPT_URL, $url);
curl_setopt ($ch, CURLOPT_POST, true);
curl_setopt ($ch, CURLOPT_POSTFIELDS, http_build_query($postData) );
curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
$xml_response  = curl_exec($ch);
```