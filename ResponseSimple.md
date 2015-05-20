ResponseSimple is an XML, returned by some API resource. It contains the following :

* status : string : message giving you the resource call's information
* error : string : message giving you more information on the resource call failure
* personal_reference : string : giving you the personal reference of the item (if relevant) 

# Example

### If call status is OK

    <!-- If call OK -->
    <body>
        <item>
            <status>Your request was taken into account!</status>
            <personal_reference>My personal ref</personal_reference>
        </item>
    </body>

    <!-- If call failure -->
    <body>
        <item>
            <error>You are not the owner of this item!</error>
        </item>
    </body>