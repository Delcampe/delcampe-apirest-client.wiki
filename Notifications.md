Notifications is the mean used by Delcampe to update you about your API actions.

For common website members, notifications are sent via email and through the Internal website's messaging system. For Delcampe's API users, notifications in XML format have been added. This format will allow users to interact with feedback. Those notifications are sent by a simple http call on the URL of your choice (feedback url) with the xml in the POST data.

To set the URL of your choice, you have two possibilities :

* If you want to set one URL for all your XML notifications or set a specific destination for each notification, call POST [/notification/settings](NotificationSettings).

After 5 unsuccessful xml notification sent on your feedback url, the xml notification will be sent on an email address. Call POST [/notification/settings](NotificationSettings) with 'Email_Error_LimitReached' notification to set this email address.

For more security, you can add, at the end of your URL, a token value of your choice. If you do so, this token will be set in each XML notification you'll receive from Delcampe, ensuring you that the notification is sent by Delcampe and not by someone else.

* Example of URL with a token : http://www.mysite.net/feedback_api.php?token=bob
* This token is set in the notifications you'll receive : `<Notification_Token>Bob</Notification_Token>`

In concrete terms, after a call of an API function, you will often receive a notification when your request is actually processed by Delcampe. For example, when you call POST [/item](itemPost), your request will first be put in a queue. Later, when your request is processed, you will automatically receive a notification giving you more information.

* The notifications sent by call on your server are in **XML format**
* The notifications are encoded in **UTF-8**
* The different notifications are recognized by their type
* You will receive the notifications in POST under the keyname **delcampeNotification**

To update a notification to the latest version, you have to disable the older one (by calling the ressource [[NotificationDelete]]) and set the new one (by calling POST [/notification/settings](NotificationSettings)). Doing so, you will have the newest version set automatically.

# Code example (PHP) showing you how to handle XML notifications

### To log the notification

    $logfileName = './log/feedbackFromDelcampeApi' . date('Ymd') . '.log';

    if (isset($_POST['delcampeNotification'])) {
        $dataWrite = $_POST['delcampeNotification'];
    }    
       
    $logFileHandler = fopen($logfileName, 'a');
    chmod ($logFileHandler, 0666);
    fwrite($logFileHandler, date('H:i:s') . ' | ' . $dataWrite . "\n");
    fclose($logFileHandler);

### To handle the XML notification as an object

    if (isset($_POST['delcampeNotification'])) {
        $dataWrite = $_POST['delcampeNotification'];
        $parsedXml = simplexml_load_string($dataWrite);
    } 

# List of XML Notifications types you could receive from Delcampe on your feedback URL

* [[Seller_Item_Add]]
* [[Seller_Item_Add_Error_Image]]
* [[Seller_Item_Update]]
* [[Seller_Item_FirstBid]]
* [[Seller_Item_Close_Sold]]
* [[Seller_Item_Close_Unsold]]
* [[Seller_Item_Close_Manually]]
* [[Seller_Item_Move]]
* [[Seller_Item_Restart]]
* [[Seller_Item_Cancelled_Sale]]
* [[Seller_Payment_Received]]
* [[Publish_Item_Error]]