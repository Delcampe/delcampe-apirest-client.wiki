ResponseBill is an XML, containing bill trackings data.

# Example

    <body>
        <trackings count="2">
            <tracking>
                <delivery_service>bpost</delivery_service>
                <tracking_number>123456</tracking_number>
                <tracking_link>https://track.bpost.cloud/123456</tracking_link>
                <tracking_type>send</tracking_type>
            </tracking>
            <tracking>
                ...
            </tracking>
        </tracking>
    </body>

- **Tracking type**: the possible values are `send` or `return`.