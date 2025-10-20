ResponseItem is an XML, containing item data.

**Caution**: the dates returned will be in UTC

# Example

### if call OK 

    <body>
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
            <renew>0</renew>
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

        // SEVERAL ITEMS CAN BE RETURNED AT ONCE, DEPENDING ON YOUR CALL

        <item>
            ...
        </item>
        <item>
            ...
        </item>
    </body>

### If call failure 

    <body>
        <error>error message</error>
    </body>

### How to interpret those results

When you retrieve a unique item without any knowledge of its state, it can be confusing to find meaning to all of those fields value.
Here is how to interpret the different fields:
- **Auction or Fixed price**: this is related to the selling type. You can determine this information by looking at the prices fields.

>If the field `<fixed_price>` is not empty, then your item has a fixed price.

>If the field `<price_starting>`, `<price_present>` or `<price_increment>` is not empty, then your item is an auction.

- **Status**: the possible values are `open`, `closed`, `archived`, `deleted`, `pending`.

- **Sold or not**: this is related to the field `<qty>`". 

>If the value is 0, this means the available stock is 0 and there for the item is sold.