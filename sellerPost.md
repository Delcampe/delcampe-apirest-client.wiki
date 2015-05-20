Call this resource to authenticate yourself and get a personal token. When calling an API resource, you might (when needed), pass as first parameter this token. See detail of each API resource to have more information.

Call /seller only once per session. Your token will be available during 30 minutes.

# Call

* syntax : /seller
* HTTP method : POST 

|param|type|description|mandatory|
|---|---|---|---|
|data*|array|array containing your personal API key received from Delcampe (see example hereunder)|mandatory|

*: in order to send the data, see PHP code example hereunder

# Response

* format : XML

Example of the response body :
    `<body>`
        `<token>MyPersonalToken</token>`
    `</body>`

# Code example (PHP)

    //RESOURCE CALL WITH POST METHOD
    $postData = array(
        'apikey' => 'MyPersonalApiKey'
    );

    $url = 'http://rest.delcampe.net/seller';
    $ch = curl_init();
    curl_setopt ($ch, CURLOPT_URL, $url);
    curl_setopt ($ch, CURLOPT_POST, true);
    curl_setopt ($ch, CURLOPT_POSTFIELDS, http_build_query($postData) );
    curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
    curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
    $xml_response = curl_exec($ch);