Call this resource to get a list of available notifications.

For more information about Delcampe's notifications, see Notifications.

# Call

* syntax : /notification?token=:TOKEN
* HTTP method : GET

|Param|Type|Description|Mandatory|
|---|---|---|---|
|token|string|secret token (see [/seller](sellerPost))|mandatory|

# Response #

  * format : XML
  * example of the response body
```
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
 <notification>Email_Default</notification>
 <notification>Email_Error_LimitReached</notification>
 <notification>Email_Association_Affiliation_Verification</notification>
 <notification>Email_Buyer_Item_Close_Unsold</notification>
 <notification>Email_Buyer_Prestige_EndBiddingMail</notification>
 <notification>Email_Buyer_Prestige_Offer_Insert</notification>
 <notification>Email_Buyer_Prestige_Offer_Update</notification>
 <notification>Email_Buyer_Prestige_Offer_Delete</notification>
 <notification>Email_Seller_Item_Add</notification>
 <notification>Email_Seller_Item_Close_Sold</notification>
 <notification>Email_Seller_Item_Close_Unsold</notification>
 <notification>Email_Seller_Prestige_Catalog_ImgProcessed</notification>
 <notification>Email_Seller_Prestige_Catalog_Preview</notification>
 <notification>Email_Seller_Prestige_Catalog_Publish</notification>
 <notification>Email_Seller_Prestige_Offer_Insert</notification> 
 <notification>Email_Seller_Prestige_Offer_Update</notification> 
 <notification>Email_Seller_Prestige_Offer_Delete</notification> 
 <notification>Email_Seller_Store_Open</notification> 
 <notification>Email_Seller_Store_Close</notification> 
 <notification>Email_Member_Inscription_Pro</notification> 
 <notification>Email_Member_Account_Update</notification> 
 <notification>Email_Member_Newsletter_Unsubscribe</notification> 
 <notification>Email_Member_Account_Close</notification> 
 <notification>Email_Member_Account_CloseConfirmation</notification> 
 <notification>Email_Member_Account_CloseUnallowed</notification> 
 <notification>Email_Wallet_Transaction_Paid_Buyer</notification> 
 <notification>Email_Buyer_DBC_NotifyLastDays</notification>
</body>
```

# Code example (PHP)
```
$url = 'http://rest.delcampe.net/notification?token=MyPersonalToken';
$ch = curl_init();
curl_setopt ($ch, CURLOPT_URL, $url);
curl_setopt ($ch, CURLOPT_CUSTOMREQUEST, "GET");
curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
$xml_response  = curl_exec($ch);
```