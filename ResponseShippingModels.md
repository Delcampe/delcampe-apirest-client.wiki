ResponseShippingConditions is an XML, giving you the list of your shipping models.

# Example

Example of the response body, giving you the list of your shipping models.

### Response

    <body>
        <shippingModel>
            <id>1</id>
            <name>Free shipping</name>
            <type>Free shipping</type>
        </shippingModel>
        <shippingModel>
            <id>2</id>
            <name>My shipping model</name>
            <type>Fixed Price</type>
        </shippingModel>
    </body>
    
### Error

    <body>
        <error>error message</error>
    </body>