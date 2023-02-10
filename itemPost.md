Call this resource to add a new auction or fixed price item on the Delcampe website.

This new item will be placed in a queue and processed later.

You can place a maximum of 99 pictures for each item.

The timezone used will be the one associated with your account. You can find it on this page : [general settings](https://www.delcampe.net/en_GB/my-account/settings/general-settings).

**Attention: there's no sandbox to make your tests**. The items you'll send will be seen by every Delcampe member. We encourage you thus to send your Test items in small quantity and to immediately close them when your test is done. 

# Call

* syntax : /item?token=:TOKEN
* HTTP method : POST

|Param|Type|Description|Mandatory|
|---|---|---|---|
|token|string|secret token (see [/seller](sellerPost))|mandatory|
|data*|array|containing the data needed to create the item. See [[Authorized Values]] to get the list of authorized values.|mandatory|

*: in order to send the data, see PHP code example hereunder

# Response

* [[ResponseSimple]]
* format : XML
* headers:
  * X-RateLimit-Remaining (remaining count available until reset)
  * X-RateLimit-Reset (reset timestamp indicator)
  * X-RateLimit-Limit (user rate total limitation by 24h)

# Notification

* [[Seller_Item_Add]]
* [[Seller_Item_Add_Error_Image]]

# Code example (PHP)

### New auction item

    $postData = array(
        'type'   => 'auction',
        'item'   => array(
            // MANDATORY DATA
            'id_category'                => 80,
            'price_starting'             => '1.00', 
            'price_increment'            => '0.01',
            'currency'                   => 'EUR',
            'title'                      => 'My title',
            'personal_reference'         => 'My personal ref',
            'id_shipping_model'          => '1',
                      
            //OPTIONAL DATA
            'date_end'                   => '2012-01-20 10:00:00',
            'duration'                   => 10,
            'description'                => 'My description',
            'renew'                      => 2,
            'option_lastminutebidding'   => false,
            'option_privatebidding'      => false,
            'option_subtitle'            => false,
            'subtitle'                   => 'My subtitle',
            'option_boldtitle'           => false,
            'option_highlight'           => false,    // related to "Colour background" fee
            'option_coloredborder'       => false,
            'option_toplisting'          => false,    // related to "Highlighting" fee
            'option_topmain'             => false,    // related to "Item on the homepage" fee
            'option_keepoptionsonrenewal'=> false,
            'prefered_end_day'           => 'mon',
            'prefered_end_hour'          => '15:00',
            'weight'                     => '50'      // mandatory if fee template used is a weight type
                      
            //OPTIONAL IMAGES
            'images'      => array(
                'http://www.mypictures.com/pic1.jpg',
                'http://www.mypictures.com/pic2.jpg'
            )
        )
    );

    //RESOURCE CALL WITH POST METHOD
    $url = 'https://rest.delcampe.net/item?token=MyPersonalToken';
    $ch = curl_init();
    curl_setopt ($ch, CURLOPT_URL, $url);
    curl_setopt ($ch, CURLOPT_POST, true);
    curl_setopt ($ch, CURLOPT_POSTFIELDS, http_build_query($postData) );
    curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
    curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
    $xml_response = curl_exec($ch);

### New fixed price item

    $postData = array(
        'type'   => 'fixedPrice',
        'item'   => array(
            // MANDATORY DATA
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

    //RESOURCE CALL WITH POST METHOD
    $url = 'https://rest.delcampe.net/item?token=MyPersonalToken';
    $ch = curl_init();
    curl_setopt ($ch, CURLOPT_URL, $url);
    curl_setopt ($ch, CURLOPT_POST, true);
    curl_setopt ($ch, CURLOPT_POSTFIELDS, http_build_query($postData) );
    curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
    curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
    $xml_response = curl_exec($ch);