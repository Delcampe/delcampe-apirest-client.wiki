ResponseSimpleBulk is an XML, returned by some API resources : 

* status : string : message giving you the resource call's information
* error : string : message giving you more information on the resource call failure
* personal_reference : string : giving you the personal reference of the item (if relevant) 

# Example

### If call is OK
    <body>
        <item>
            <status>Your request was taken into account!</status>
            <personal_reference>My personal ref</personal_reference>
        </item>
        <item>
            ...
        </item>
        <item>
            ...
        </item>
    </body>

### If call failure

    <body>
        <item>
            <error>Error message</error>
        </item>
    </body>
