ResponseCategory is an XML, returned by some API resources.

# Example

Example of the response body, giving you a list of Delcampe's categories (regarding parent ID set to 0) 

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