Call this resource to get the list of Delcampe's categories you can use in [/item](itemPost).

# Call

* syntax : /category?token=:TOKEN&lang=:LANG&idParent=:ID_PARENT&showOnlyLeaves=:SHOW_ONLY_LEAVE
* HTTP method : GET 

|Param|Type|Description|Mandatory|
|---|---|---|---|
|token|string|secret token (see [/seller](sellerPost))|mandatory|
|lang|string|The language in which you want the categories to appear. Default value : E. See hereunder allowed values|optional|
|id_parent|int|The parent category ID. If you don't specify a parent category ID, it returns the 8 main categories on Delcampe|optional|
|show_only_leaves|int|Default value : 0. Possible values : 0 or 1. If set to 1, this resource returns only the categories in which you can post items (the categories leaves from the category tree - without child category). If set to 0, it returns all the categories. |optional|

For the **lang** parameter, you can specify one of the following values : 
* E : english
* F : français
* I : italiano
* S : español
* G : german
* N : nederlands

# Response

* format : XML
* [[ResponseCategory]] : giving you more information on the function call result 

# Code example (PHP)

    $url = 'http://rest.delcampe.net/category?token=MyPersonalToken';
    $ch = curl_init();
    curl_setopt ($ch, CURLOPT_URL, $url);
    curl_setopt ($ch, CURLOPT_CUSTOMREQUEST, "GET");
    curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
    curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
    $xml_response  = curl_exec($ch);
