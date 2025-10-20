ResponseLog is an XML containing logs from notifications sent to your server.

```
<body>
  <logs>
    <log>
      <id_notification>4567</id_notification>
      <id_user>01234</id_user>
      <channel>Curl</channel>
      <type>Seller_Item_Add</type>
      <destination>http://mydestination.com</destination>
      <active/>
    </log>
    <log>
      <id>550e8400-e29b-41d4-a716-446655440000</id>
      <attempt>0</attempt>
      <date>1970-01-01 00:00:00</date>
      <notification_type>Seller_Item_Add</notification_type>
      <request_url>https://your_website.com/delcampe_notifications</request_url>
      <request_ip>127.0.0.1</request_ip>
      <request_method>POST</request_method>
      <error></error>
      <redirect_count>0</redirect_count>
      <redirect_url>0</redirect_url>
      <response_status_code>200</response_status_code>
      <response_reason_phrase>OK</response_reason_phrase>
      <response_body></response_body>
      <namelookup_time>0.000057</namelookup_time>
      <connect_time>0.000000</connect_time>
      <transfer_time>0.127947</transfer_time>
      <redirect_time>0.000000</redirect_time>
    </log>
  </logs>
</body>
```