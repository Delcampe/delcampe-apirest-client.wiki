### When is it sent?
When there is an error on an item creation

### Example
```
<?xml version="1.0" encoding="UTF-8"?>
<Delcampe_Notification>
    <Notification_Token>MyNotificationToken</Notification_Token>
    <Notification_Datetime>2024-03-20T12:23:23+02:00</Notification_Datetime>
    <Notification_Type>Publish_Item_Error</Notification_Type>
    <Notification_Data>
        <item_title>My item</item_title>
        <personal_reference>123456</personal_reference>
        <error>error message</error>
    </Notification_Data>
</Delcampe_Notification>
```