# Response layout

    <?xml version="1.0" encoding="UTF-8"?>
    <Delcampe_Notification>
        <Notification_Token>MyPersonalToken</Notification_Token>
        <Notification_Datetime>2012-01-23 11:20:17</Notification_Datetime>
        <Notification_Data>
            <Headers>
                <Ressource>/item/auction/opened</Ressource>
                <Action>GET</Action>
                <Status>200</Status>
            </Headers>
         
            <body>
                <!-- Here the response body -->
            </body>
        </Notification_Data>
    </Delcampe_Notification>

|Tag|Explanation|
|---|---|
|Delcampe_Notification|This tag defines the overall response to the client. Information from our server cannot be sent outside of this tag.|
|Notification_Token|Your personal token|
|Notification_Datetime|Date of your request|
|Notification_Data|contains the response data|
|Headers|Headers containing certain information related to the initial request|
|Ressource|The resource you have called|
|Action|HTTP request method|
|Status|HTTP status code|
|body|The response body|

# Responses type

* [[ResponseItem]]
* [[ResponseSimple]]
* [[ResponseSimpleBulk]]
* [[ResponseTime]]
* [[ResponseBuyer]]
* [[ResponseSeller]]
* [[ResponseSellerToken]]
* [[ResponseNotification]]
* [[ResponseNotificationSetting]]
* [[ResponseCategory]]
* [[ResponseCloseItemReasons]]

# Example response

If you call resource [/item/auction/opened](itemAuctionOpened) :

    <?xml version="1.0" encoding="UTF-8"?>
    <Delcampe_Notification>
        <Notification_Token>9115e712229ad33ba2709ecbdb627c23</Notification_Token>
        <Notification_Datetime>2012-01-23 10:54:16</Notification_Datetime>
        <Notification_Data>
            <Headers>
                <Ressource>item/auction/opened</Ressource>
                <Action>GET</Action>
                <Status>202</Status>
            </Headers>
            <body>
                <item>
                    <id_item>0123456789</id_item>
                    <id_category>9</id_category>
                    <title>My title</title>
                    <subtitle/>
                    <personal_reference/>
                    <description>My description</description>
                    <status>open</status>
                    <price_starting>0.01</price_starting>
                    <fixed_price/>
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
                    ....
                </item>
            </body>
        </Notification_Data>
    </Delcampe_Notification>