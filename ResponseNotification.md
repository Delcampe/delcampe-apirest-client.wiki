ResponseNotification is an XML containing the available notifications from Delcampe.

```
<?xml version="1.0" encoding="UTF-8"?>
<Delcampe_Notification>
    <Notification_Token></Notification_Token>
    <Notification_Datetime>2018-05-25 12:52:59</Notification_Datetime>
    <Notification_Data>
        <Headers>
            <Ressource>notification</Ressource>
            <Action>GET</Action>
            <Status>200</Status>
        </Headers>
            <body>
                <notification>Curl_Default</notification>
                <notification>Curl_Seller_Item_Add</notification>
                <notification>Curl_Seller_Item_Close_Manually</notification>
                <notification>Curl_Seller_Item_Close_Sold</notification>
                <notification>Curl_Seller_Item_Close_Unsold</notification>
                <notification>Curl_Seller_Item_FirstBid</notification>
                <notification>Curl_Seller_Item_Add_Error_Image</notification>
                <notification>Curl_Seller_Item_Move</notification>
                <notification>Curl_Seller_Item_Update</notification>
                <notification>Curl_Seller_Item_Cancelled</notification>
            </body>
    </Notification_Data>
</Delcampe_Notification>
```