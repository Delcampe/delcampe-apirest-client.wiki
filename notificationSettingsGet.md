Call this resource to get your notifications settings.

For more information about Delcampe's notifications, see Notifications.

# Call

* syntax : /notification/settings?token=:TOKEN
* HTTP method : GET

|Param|Type|Description|Mandatory|
|---|---|---|---|
|token|string|secret token (see [/seller](sellerPost))|mandatory|

# Response

  * format : XML
  * example of the response body, giving you a list of your notifications settings
```
<body>
  <notification_settings>
    <id_notification>4567</id_notification>
    <id_user>01234</id_user>
    <channel>Curl</channel>
    <type>Seller_Item_Add</type>
    <destination>http://mydestination.com</destination>
    <active/>
  </notification_settings>
  <notification_settings>
    <id_notification>4568</id_notification>
    <id_user>01234</id_user>
    <channel>Curl</channel>
    <type>Seller_Item_Add</type>
    <destination>http://mydestination.com</destination>
    <active>1</active>
  </notification_settings>
</body>
```

# Code example (PHP)
```
$url = 'http://rest.delcampe.net/notification/settings?token=MyPersonalToken';
$ch = curl_init();
curl_setopt ($ch, CURLOPT_URL, $url);
curl_setopt ($ch, CURLOPT_CUSTOMREQUEST, "GET");
curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
$xml_response  = curl_exec($ch);
```