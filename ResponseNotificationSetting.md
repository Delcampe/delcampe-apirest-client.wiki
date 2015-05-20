ResponseNotificationSetting is an XML containing setting for given notification ID.

```
<body>
  <notification_settings>
    <id_notification>4567</id_notification>
    <id_user>01234</id_user>
    <channel>Curl</channel>
    <type>Seller_Item_Add</type>
    <destination>http://mydestination.com</destination>
    <active/>
  </notification_settings>
  <notification_settings>
    <id_notification>4568</id_notification>
    <id_user>01234</id_user>
    <channel>Curl</channel>
    <type>Seller_Item_Add</type>
    <destination>http://mydestination.com</destination>
    <active>1</active>
  </notification_settings>
</body>
```