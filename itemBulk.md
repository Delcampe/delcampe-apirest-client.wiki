Call this resource to add multiple auction items on the Delcampe website at once.

You can place a maximum of 99 pictures for each item.

You can send a maximum of 1000 items at once.

The new items will be placed in a queue and processed later.

**Attention: there's no sandbox to make your tests**. The items you'll send will be seen by every Delcampe member. We encourage you thus to send your Test items in small quantity and to immediately close them when your test is done. 

# Call

* syntax : /item/bulk?token=:TOKEN
* HTTP method : POST

|Param|Type|Description|Mandatory|
|---|---|---|---|
|token|string|secret token (see [/seller](sellerPost))|mandatory|
|data*|array|containing the data needed to create an item.  See [[Authorized Values]] to get the list of authorized values.|mandatory|

*: in order to send the data, see PHP code example hereunder

# Response

* format : XML
* [[ResponseSimpleBulk]], giving you more information on the function call result 

# Notification

* Seller_Item_Add


# Code example (PHP)

### Mulitple auction items

    $dataBulk = array('type' => 'auction', 'items' => array() );

    for ($i = 0; $i < 5; $i++) {
        $postData = array(
            'type'   => 'auction',
            'item'   => array(
                // MANDATORY DATA
                'id_country'                 => 0,
                'id_category'                => 80,
                'price_starting'             => '1.00', 
                'price_increment'            => '0.01',
                'currency'                   => 'EUR',
                'title'                      => 'My title',
                'personal_reference'         => 'My personal ref',
                      
                //OPTIONAL DATA
                'price_reserve'              => '5.00',
                'date_end'                   => '2012-01-20 10:00:00',
                'duration'                   => 10,
                'description'                => 'My description',
                'renew'                      => 2,
                'option_lastminutebidding'   => false,
                'option_privatebidding'      => false,
                'option_subtitle'            => false,
                'subtitle'                   => 'My subtitle',
                'option_boldtitle'           => false,
                'option_highlight'           => false,
                'option_coloredborder'       => false,
                'option_toplisting'          => false,
                'option_topcategory'         => false,
                'option_topmain'             => false,
                'option_keepoptionsonrenewal'=> false,
                'prefered_end_day'           => 'mon',
                'prefered_end_hour'          => '15:00',
                      
                //OPTIONAL IMAGES
                'images'      => array(
                    'http://www.mypictures.com/pic1.jpg',
                    'http://www.mypictures.com/pic2.jpg'
                )
            )
        );

        $dataBulk['items'][] = $postData;

    }

    //RESOURCE CALL WITH POST METHOD
    $url = 'http://rest.delcampe.net/item/bulk?token=MyPersonalToken';
    $ch = curl_init();
    curl_setopt ($ch, CURLOPT_URL, $url);
    curl_setopt ($ch, CURLOPT_POST, true);
    curl_setopt ($ch, CURLOPT_POSTFIELDS, http_build_query($dataBulk) );
    curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
    curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
    $xml_response  = curl_exec($ch);

### Mulitple fixed price items

    $dataBulk = array('type' => 'fixedPrice', 'items' => array() );

    for ($i = 0; $i < 5; $i++) {
        $postData = array(
            'type'   => 'auction',
            'item'   => array(
                // MANDATORY DATA
                'id_country'                 => 0,
                'id_category'                => 80,
                'fixed_price'                => '1.00', 
                'currency'                   => 'EUR',
                'title'                      => 'My title',
                'personal_reference'         => 'My personal ref',
 
                //OPTIONAL DATA
                'qty'                        => 3,
                'date_end'                   => '2012-01-20 10:00:00',
                'duration'                   => 10,
                'description'                => 'My description',
                'renew'                      => 2,
                'option_lastminutebidding'   => false,
                'option_privatebidding'      => false,
                'option_subtitle'            => false,
                'subtitle'                   => 'My subtitle',
                'option_boldtitle'           => false,
                'option_highlight'           => false,
                'option_coloredborder'       => false,
                'option_toplisting'          => false,
                'option_topcategory'         => false,
                'option_topmain'             => false,
                'option_keepoptionsonrenewal'=> false,
                'prefered_end_day'           => 'mon',
                'prefered_end_hour'          => '15:00',
                      
                //OPTIONAL IMAGES
                'images'      => array(
                    'http://www.mypictures.com/pic1.jpg',
                    'http://www.mypictures.com/pic2.jpg'
                )
            )
        );

        $dataBulk['items'][] = $postData;
    }

    //RESOURCE CALL WITH POST METHOD
    $url = 'http://rest.delcampe.net/item/bulk?token=MyPersonalToken';
    $ch = curl_init();
    curl_setopt ($ch, CURLOPT_URL, $url);
    curl_setopt ($ch, CURLOPT_POST, true);
    curl_setopt ($ch, CURLOPT_POSTFIELDS, http_build_query($dataBulk) );
    curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
    curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
    $xml_response  = curl_exec($ch);