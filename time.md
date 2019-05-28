Call this resource to get Delcampe's server time

# Call

* syntax : /time
* HTTP method : GET 

# Response

* [[ResponseTime]]
* format : XML

# Code example (PHP)

    $url = 'https://rest.delcampe.net/time';
    $ch = curl_init();
    curl_setopt ($ch, CURLOPT_URL, $url);
    curl_setopt ($ch, CURLOPT_CUSTOMREQUEST, "GET");
    curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
    curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
    $xml_response  = curl_exec($ch);