Call this resource to get a list of available notifications.

For more information about Delcampe's notifications, see Notifications.

# Call

* syntax : /notification?token=:TOKEN
* HTTP method : GET

|Param|Type|Description|Mandatory|
|---|---|---|---|
|token|string|secret token (see [/seller](sellerPost))|mandatory|

# Response #
* [[ResponseNotification]]
* format : XML

# Code example (PHP)
```
$url = 'https://rest.delcampe.net/notification?token=MyPersonalToken';
$ch = curl_init();
curl_setopt ($ch, CURLOPT_URL, $url);
curl_setopt ($ch, CURLOPT_CUSTOMREQUEST, "GET");
curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
$xml_response  = curl_exec($ch);
```