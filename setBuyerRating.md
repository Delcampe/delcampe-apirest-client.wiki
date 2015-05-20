Call this ressource to give a feedback to one of your buyers

# Call

* syntax : item/:id/buyer/rating?token=MyPersonalToken
* HTTP method : POST

  * parameter 1 : string : secret token
  * parameter 2 : _array_ : containing the data needed to give a feedback.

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

$url = 'http://rest.delcampe.net/item/1234/buyer/rating?token=MyPersonalToken';
$ch = curl_init();
curl_setopt ($ch, CURLOPT_URL, $url);
curl_setopt ($ch, CURLOPT_POST, true);
curl_setopt ($ch, CURLOPT_POSTFIELDS, http_build_query($postData) );
curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
$xml_response  = curl_exec($ch);
```