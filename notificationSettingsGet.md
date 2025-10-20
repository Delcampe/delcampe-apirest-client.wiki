Call this resource to get your notifications settings.

For more information about Delcampe's notifications, see [[Notifications]].

# Call

* syntax : /notification/settings?token=:TOKEN
* HTTP method : GET

|Param|Type|Description|Mandatory|
|---|---|---|---|
|token|string|secret token (see [/seller](sellerPost))|mandatory|

# Response
* [[ResponseNotificationSetting]]
* format : XML

# Code example (PHP)
```
$url = 'https://rest.delcampe.net/notification/settings?token=MyPersonalToken';
$ch = curl_init();
curl_setopt ($ch, CURLOPT_URL, $url);
curl_setopt ($ch, CURLOPT_CUSTOMREQUEST, "GET");
curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
$xml_response  = curl_exec($ch);
```