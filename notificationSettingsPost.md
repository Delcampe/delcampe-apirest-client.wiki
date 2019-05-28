Call this resource to add a new notification destination for a specific notification type.

  * Email notifications begins with 'Email'
  * XML notifications begins with 'Curl'

For more information about Delcampe's notifications, see [Notifications](Notifications).

# Call

* syntax : /notification/settings?token=:TOKEN
* HTTP method : POST

|Param|Type|Description|Mandatory|
|---|---|---|---|
|token|string|secret token (see [/seller](sellerPost))|mandatory|
|data*|array|Array containing notification type and destination|mandatory|

*: in order to send parameters, see PHP code example hereunder

* note : to add a _FailOver_ email address, use this notification type : 'Email\_Error\_LimitReached'

# Response

* [[ResponseSimple]]
* format : XML

# Code example (PHP)
```
//RESOURCE CALL WITH POST METHOD

$postData = array(
    'notificationType' => 'Curl_Seller_Item_Add',
    'destination'      => 'http://www.mysite.net/feedback_api.php?token=bob'
);

$url = 'https://rest.delcampe.net/notification/settings?token=MyPersonalToken';
$ch = curl_init();
curl_setopt ($ch, CURLOPT_URL, $url);
curl_setopt ($ch, CURLOPT_POST, true);
curl_setopt ($ch, CURLOPT_POSTFIELDS, http_build_query($postData) );
curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
$xml_response  = curl_exec($ch);
```