ResponseBill is an XML, containing item data.

**Caution**: the dates returned will be in UTC

# Example

### if call OK 

    <body>
        <bill>
            <id>1234</id>
            <trackings count="1">
                <tracking>
                    <delivery_service>bpost</delivery_service>
                    <tracking_number>123456</tracking_number>
                    <tracking_link>https://track.bpost.cloud/123456</tracking_link>
                </tracking>
            </tracking>
            <items>
                <item>
                    <id_item>0123456789</id_item>
                    <id_category>9</id_category>
                    <title>My title</title>
                    <subtitle/>
                    <personal_reference/>
                    <description>My description</description>
                    <status>open</status>
                    <selling_type>bid</selling_type>
                    <fixed_price>0</fixed_price>
                    <price_starting>0.01</price_starting>
                    <price_present>2.00</price_present>
                    <price_increment>0.01</price_increment>
                    <currency>EUR</currency>
                    <creation_date>2011-01-19 00:00:00</creation_date>
                    <date_start>2011-01-19 00:00:00</date_start>
                    <date_end>2011-01-20 00:00:00</date_end>
                    <duration>7</duration>
                    <prefered_end_day/>
                    <prefered_end_hour/>
                    <qty/>
                    <renew></renew>
                    <renew_count>150</renew>
                    <bids>1</bids>
                    <shipping-model-id>1</shipping-model-id>
                    <weight>10</weight>
                    <visit_count>53</visit_count>
                    <follower_count>2</follower_count>
                    <option_boldtitle>0</option_boldtitle>
                    <option_coloredborder>0</option_coloredborder>
                    <option_highlight>0</option_highlight>
                    <option_keepoptionsonrenewal>0</option_keepoptionsonrenewal>
                    <option_lastminutebidding>0</option_lastminutebidding>
                    <option_privatebidding>0</option_privatebidding>
                    <option_subtitle>0</option_subtitle>
                    <option_topcategory>0</option_topcategory>
                    <option_toplisting>0</option_toplisting>
                    <option_topmain>0</option_topmain>
        
                    <images>
                        <image>...</image>
                        ...
                    </images>
                    <buyer> 
                        <buyer_id>44393</buyer_id> 
                        <buyer_nickname>TestAccount</buyer_nickname> 
                        <buyer_email>account@test.com</buyer_email> 
                        <buyer_spoken_languages></buyer_spoken_languages> 
                        <buyer_language>French</buyer_language> 
                        <buyer_firstname>Delcampe</buyer_firstname> 
                        <buyer_surname>Team</buyer_surname> 
                        <buyer_address>Sesame street</buyer_address> 
                        <buyer_zipcode>5514</buyer_zipcode> 
                        <buyer_city>Enghien</buyer_city> 
                        <buyer_state></buyer_state> 
                        <buyer_country>FR</buyer_country> 
                        <buyer_phone>555.22.67</buyer_phone> 
                        <buyer_rating_nbr>192</buyer_rating_nbr> 
                        <buyer_rating_percentage>92</buyer_rating_percentage> 
                    </buyer>
                </item>
                <item>
                    ...
                </item>
            </item>
    </body>
