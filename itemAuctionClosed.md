Call this resource to get the list of unsold closed auction items.

If you want, you can pass, after your token, two more parameters. Those 2 parameters will be used, on our side, in a LIMIT x,y SQL statement.

### Call ###

  * syntax : /item/auction/closed?token=MyPersonalToken&startingItem=0&numberOfItems=100&order=asc
  * HTTP method : GET

  * parameter : _string_ : secret token
  * parameter : _int_ : (optional) the first item you want to be returned
  * parameter : _int_ : (optional) the number of items you want to be returned
  * parameter : _string_ : (optional) 'asc' : returns the items in ascending order; 'desc' : returns the items in descending order

  * examples :
    * /item/auction/closed?token=MyPersonalToken&startingItem=0&numberOfItems=100 : returns the first 100 items.
    * /item/auction/closed?token=MyPersonalToken&startingItem=100&numberOfItems=500 : returns 500 items, beginning at the hundredth item.

### Response ###
  * format : XML
  * ResponseItem, giving you a list of unsold auction items

### Notification ###

  * None
### Code example (PHP) ###
```
$url = 'http://rest.delcampe.net/item/auction/closed?token=MyPersonalToken';
$ch = curl_init();
curl_setopt ($ch, CURLOPT_URL, $url);
curl_setopt ($ch, CURLOPT_CUSTOMREQUEST, "GET");
curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
$xml_response  = curl_exec($ch);
```