Call this resource to update an existing item. If you update the images of an item, all existing images of this item will be lost and replaced by the new ones.

You can also call this resource to restart a non sold closed item. 

You cannot update an item for which at least one quantity has been sold.

# Call

* syntax : /item/:ID?token=:TOKEN
* HTTP method : PUT 

|Param|type|description|mandatory|
|---|---|---|---|
|id|int|id of the item you want to update or restart|mandatory|
|token|string|secret token (see [/seller](sellerPost))|mandatory|
|data*|array|containing the data to update. See [[Authorized Values]] to get the list of authorized values.|mandatory|

*: in order to send the data, see PHP code example hereunder

# Response

* [[ResponseSimple]]
* format : XML

# Notification

* [[Seller_Item_Update]]

# Code example (PHP)

    //DATA TO UPDATE
    $postData = array(
        'item'   => array(
            'title'              => 'My title',
            'personal_reference' => 'My personal ref',
            'qty'                => 3,
            'description'        => 'My description',
            'id_shipping_model'          => '1'
        )
    );

    //DATA TO RESTART AN ITEM
    $postData['item']['action'] = 'restart';
    
    //RESOURCE CALL WITH PUT METHOD
    $url = 'https://rest.delcampe.net/item/1234?token=MyPersonalToken';
    $ch = curl_init();
    curl_setopt ($ch, CURLOPT_URL, $url);
    curl_setopt ($ch, CURLOPT_POSTFIELDS, http_build_query($postData) );
    curl_setopt ($ch, CURLOPT_CUSTOMREQUEST, "PUT");
    curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
    curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
    $xml_response  = curl_exec($ch);