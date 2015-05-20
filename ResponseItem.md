ResponseItem is an XML, returned by some API resources :

# Example

### if call OK 

    <body>
        <item>
            <id_item>0123456789</id_item>
            <id_country>0</id_country>
            <id_category>9</id_category>
            <title>My title</title>
            <subtitle/>
            <personal_reference/>
            <description>My description</description>
            <price_starting>0.01</price_starting>
            <fixed_price/>
            <price_present>2.00</price_present>
            <price_increment>0.01</price_increment>
            <currency>EUR</currency>
            <date_end>2011-01-20 00:00:00</date_end>
            <duration>7</duration>
            <prefered_end_day/>
            <prefered_end_hour/>
            <qty/>
            <renew>0</renew>
            <bids>1</bids>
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
        </item>
        <item>
            <id_item>0123456790</id_item>
            <id_country>0</id_country>
            <id_category>9</id_category>
            <title>My title</title>
            <subtitle/>
            <personal_reference/>
            <description>My description</description>
            <price_starting>0.01</price_starting>
            <fixed_price/>
            <price_present>2.00</price_present>
            <price_increment>0.01</price_increment>
            <currency>EUR</currency>
            <date_end>2011-01-20 00:00:00</date_end>
            <duration>7</duration>
            <prefered_end_day/>
            <prefered_end_hour/>
            <qty/>
            <renew>0</renew>
            <bids>1</bids>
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
            </item>
    </body>

### If call failure 

    <body>
        <error>error message</error>
    </body>