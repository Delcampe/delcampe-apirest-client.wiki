Call this resource to get Delcampe's server time

# Call

* syntax : /time
* HTTP method : GET 

# Response

* format : XML

* response : timestamp : Delcampe's server time

example of the response body

    <body>
        <time>1327313342</time>
    </body>

# Code example (PHP)

    $url = 'http://rest.delcampe.net/time';
    $ch = curl_init();
    curl_setopt ($ch, CURLOPT_URL, $url);
    curl_setopt ($ch, CURLOPT_CUSTOMREQUEST, "GET");
    curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
    curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
    $xml_response  = curl_exec($ch);