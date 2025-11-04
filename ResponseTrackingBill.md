ResponseBill is an XML, containing item data.

**Caution**: the dates returned will be in UTC

# Example

### if call OK 

    <body>
        <bill>
            <trackings count="2">
                <tracking>
                    <id>456</id>
                    <delivery_service>bpost</delivery_service>
                    <tracking_number>123456</tracking_number>
                    <tracking_link>https://track.bpost.cloud/123456</tracking_link>
                </tracking>
                <tracking>
                    ...
                </tracking>
            </tracking>
    </body>
