ResponseBuyer is an XML, returned by some API resources.

# Example

### If call is OK 

    <body> 
        <buyer> 
            <buyer_id>44393</buyer_id> 
            <buyer_nickname>TestAccount</buyer_nickname> 
            <buyer_email>account@test.com</buyer_email> 
            <buyer_spoken_languages></buyer_spoken_languages> 
            <buyer_language>French</buyer_language> 
            <buyer_firstname>Delcampe</buyer_firstname> 
            <buyer_surname>Team</buyer_surname> 
            <buyer_address>Sesame street</buyer_address> 
            <buyer_zipcode>5514</buyer_zipcode> 
            <buyer_city>Enghien</buyer_city> 
            <buyer_state></buyer_state> 
            <buyer_country>FR</buyer_country> 
            <buyer_phone>555.22.67</buyer_phone> 
            <buyer_rating_nbr>192</buyer_rating_nbr> 
            <buyer_rating_percentage>92</buyer_rating_percentage> 
        </buyer> 
    </body

### If call failure 

    <body>
        <error>error message</error>
    </body>