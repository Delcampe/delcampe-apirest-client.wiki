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
* [[ResponseCategory]] : example of the response body, giving you a list of Delcampe's categories (regarding parent ID set) 

<body>
    <category>
        <id>-2</id>
        <id_site>2</id_site>
        <name>Postcards</name>
        <id_parent>0</id_parent>
        <child>1</child>
        <selectable>1</selectable>
        <parent_path>0,-2</parent_path>
        <parent_path_verbose>Postcards</parent_path_verbose>
    </category>
    <category>
        <id>-1</id>
        <id_site>1</id_site>
        <name>Stamps</name>
        <id_parent>0</id_parent>
        <child>1</child>
        <selectable>1</selectable>
        <parent_path>0,-1</parent_path>
        <parent_path_verbose>Stamps</parent_path_verbose>
    </category>
    <category>
        <id>-3</id>
        <id_site>3</id_site>
        <name>Coins &amp; Banknotes</name>
        <id_parent>0</id_parent>
        <child>1</child>
        <selectable>1</selectable>
        <parent_path>0,-3</parent_path>
        <parent_path_verbose>Coins &amp; Banknotes</parent_path_verbose>
    </category>
</body>

# Code example (PHP)

    $url = 'http://rest.delcampe.net/category?token=MyPersonalToken';
    $ch = curl_init();
    curl_setopt ($ch, CURLOPT_URL, $url);
    curl_setopt ($ch, CURLOPT_CUSTOMREQUEST, "GET");
    curl_setopt ($ch, CURLOPT_FOLLOWLOCATION, true);
    curl_setopt ($ch, CURLOPT_RETURNTRANSFER, true);
    $xml_response  = curl_exec($ch);
