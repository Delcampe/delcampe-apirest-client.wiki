* When is it send ?
    * after a call of POST [/item](itemPost), when the request is processed

### Example
```
<?xml version="1.0" encoding="UTF-8"?>
  <Delcampe_Notification>
    <Notification_Token>MyNotificationToken</Notification_Token>
    <Notification_Datetime>2010-06-15T15:19:21+02:00</Notification_Datetime>
    <Notification_Type>Seller_Item_Add</Notification_Type>
    <Notification_Data>
      <id_item>8594429382</id_item>
      <personal_reference>MyPersonalReference</personal_reference>
    </Notification_Data>
  </Delcampe_Notification>
```