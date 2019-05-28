Call this resource to change the status (on/off) of a specific notification. By calling this resource, the status of the notification will switch from on to off or from off to on, depending on the current status. You will no longer receive the specified notification if it is set to off.

For more information about the Delcampe's notifications, see [[Notifications]].

# Call

* syntax : /notification/:ID?token=:TOKEN
* HTTP method : DELETE

|Param|Type|Description|Mandatory|
|---|---|---|---|
|id|int|id of the notification you want to change. Call [/notification/settings](notificationSettingsGet) to get the IDs of your notifications|mandatory|
|token|string|secret token (see [/seller](sellerPost))|mandatory|

# Response
* [[ResponseSimple]]
* format : XML

# Code example (PHP)
```
//RESOURCE CALL WITH DELETE METHOD

$url = 'https://rest.delcampe.net/notification/1234?token=MyPersonalTokens';

$ch = curl_init();
curl_setopt ($ch, CURLOPT_URL, $url);
curl_setopt ($ch, CURLOPT_CUSTOMREQUEST, "DELETE");
curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
$xml_response  = curl_exec($ch);
```