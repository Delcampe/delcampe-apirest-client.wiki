### When is it sent?
When a payment is received

### Example
```
<?xml version="1.0" encoding="UTF-8"?>
<Delcampe_Notification>
    <Notification_Token>MyNotificationToken</Notification_Token>
    <Notification_Datetime>2024-03-20T12:23:23+02:00</Notification_Datetime>
    <Notification_Type>Seller_Payment_Received</Notification_Type>
    <Notification_Data>
        <id_bill>123</id_bill>
        <total_amount>10€</total_amount>
        <seller_amount>9€</seller_amount>
        <seller_nickname>nickname</seller_nickname>
        <buyer_comment>comment</buyer_comment>
        <transaction_id>456</transaction_id>
        <shipping_method>normal_letter</shipping_method>
        <payment_method>Mangopay</payment_method>
        <item_list>
            <item>
                <item_title>title</item_title>
                <qty>1</qty>
                <personal_reference>ref</personal_reference>
                <url_to_item>url</url_to_item>
            </item>
        </item_list>
        <buyer_id>789</buyer_id>
        <buyer_nickname>nickname</buyer_nickname>
        <buyer_email>email</buyer_email>
        <buyer_spoken_languages>en_GB,fr</buyer_spoken_languages>
        <buyer_language>en_GB</buyer_language>
        <buyer_firstname>firstname</buyer_firstname>
        <buyer_surname>surname</buyer_surname>
        <buyer_address>address</buyer_address>
        <buyer_zipcode>zipcode</buyer_zipcode>
        <buyer_city>city</buyer_city>
        <buyer_state>state</buyer_state>
        <buyer_country>country</buyer_country>
        <buyer_rating_nbr>1</buyer_rating_nbr>
        <buyer_rating_percentage>100</buyer_rating_percentage>
    </Notification_Data>
</Delcampe_Notification>
```