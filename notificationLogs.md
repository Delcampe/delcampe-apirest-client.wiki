Call this resource to get the logs of all delcampe's notifications sent to your server.

For more information about Delcampe's notifications, see [[Notifications]].

# Call

* syntax : /notification/logs?token=:TOKEN
* HTTP method : GET

|Param|Type|Description|Mandatory|
|---|---|---|---|
|token|string|secret token (see [/seller](sellerPost))|mandatory|
|from|date|the from date in ISO time (2026-04-07T21:41:00) |optional|
|to|date|the to date in ISO time (2026-04-07T21:41:00)|optional|

# Response
* [[ResponseLog]]
* format : XML

# Code example (PHP)
```
$url = 'https://rest.delcampe.net/notification/logs?token=MyPersonalToken';
$ch = curl_init();
curl_setopt ($ch, CURLOPT_URL, $url);
curl_setopt ($ch, CURLOPT_CUSTOMREQUEST, "GET");
curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
$xml_response  = curl_exec($ch);
```