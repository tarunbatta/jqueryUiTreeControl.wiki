### Properties
S.No. 	| Property Name			| Type					| Description
--------|-----------------------|-----------------------|--------------------------
1		| containerid			| string				| The container div where the tree control needs to be populated.
2		| url					| string				| In case where the data source for the tree is either a external file / page / service, the url or path needs to be specified.
3		| async					| boolean 				| Only in case url is specified, where the service call would be 
4		| dataset				| object (json / xml)	| Should be specified only in case a local json/xml object is used to populate data in tree.
5		| datatype				| enum					| Specifies whether the type of data is either json or xml. Possible values are $treedatatype.Json and $treedatatype.Xml.
6		| dataformat			| enum					| Specifies the format of the data. Linear data should specify the parentId in the node, but the same is not required in Hierarchy as the parent-child relationship is already established. Possible values are $treedataformat.Linear and $treedataformat.Hierarchy.
7		| class_node_collapse	| string				| Class to be used for Collapse node. The jquery-ui icons can be referred from [link](http://jquery-ui.googlecode.com/svn/tags/1.6rc5/tests/static/icons.html).
8		| class_node_expand		| string				| Class to be used for Expand node. The jquery-ui icons can be referred from [link](http://jquery-ui.googlecode.com/svn/tags/1.6rc5/tests/static/icons.html).
9		| class_node_item		| string				| Class to be used for item node with no child. The jquery-ui icons can be referred from [link](http://jquery-ui.googlecode.com/svn/tags/1.6rc5/tests/static/icons.html).
10		| collapse_tree			| boolean				| Whether to collapse the complete tree.
11		| class_node_highlight	| string				| Class to be used for highlighting selected node.
12		| class_node_add		| string				| Class to be used for add node button. The jquery-ui icons can be referred from [link](http://jquery-ui.googlecode.com/svn/tags/1.6rc5/tests/static/icons.html).
13		| class_node_remove		| string				| Class to be used for remove node button. The jquery-ui icons can be referred from [link](http://jquery-ui.googlecode.com/svn/tags/1.6rc5/tests/static/icons.html).
14		| show_button_check		| boolean				| Whether to show checkbox for a node.
15		| show_node_add			| boolean				| Whether to show add button for a node.
16		| show_node_remove		| boolean				| Whether to show remove button for a node.
17		| node_remove_message	| string				| The confirm message to be displayed before deleting the node.

### Event execution Life Cycle
1. onstart
2. onprocessingstart
3. onbeforedataconversion
4. onafterdataconversion
5. onprocessingcomplete
6. onrenderstart
7. onbeforenodeinsert
8. onafternodeinsert
9. onrendercomplete
10. onend

### Event Details
S.No. 	| Event Name				| Signature									| Description
--------|---------------------------|-------------------------------------------|------------------------------------------------------------------------------------------------------
1		| onstart					| function()								| this event is fired on the start of the plugin.
2		| onprocessingstart			| function()								| this event is fired before the processing of data is to be started. At this stage the data is fetched from the source.
3		| onbeforedataconversion	| function()								| this event is fired before the data is converted into internal format.
4		| onafterdataconversion		| function()								| this event is fired after the data is converted into internal format.
5		| onprocessingcomplete		| function()								| this event is fired after the processing of data is complete.
6		| onrenderstart				| function()								| this event is fired at the start of the tree rendering.
7		| onbeforenodeinsert		| function(node)							| this event is fired before a node is inserted in the tree. The parameter "node" in this function is the node object to be added to the tree.
8		| onafternodeinsert			| function(node)							| this event is fired after a node is inserted in the tree. The parameter "node" in this function is the node object to be added to the tree.
9		| onrendercomplete			| function()								| this event is fired at the when rendering the tree is complete.
10		| onend						| function()								| this event is fired at the end of the plugin.
11		| onprocessingerror			| function(xhr, ajaxOptions, thrownError)	| this event is fired when an error has been encountered while fetching data for the tree. The parameter, "xhr" is the XmlHttpRequest object; and "ajaxOptions" is the ajax options object; and "thrownError" is the error object.
12		| onselectednode			| function(node, sender)					| this event is fired when a node is selected from the tree. The parameter "node" in this function is the selected node element in the tree. The parameter "sender" is the event object.

### Node Data-Structure
S.No. 	| Attribute Name	| Type		| Description
--------|-------------------|-----------|--------------------------
1		| id				| int		| The id of the node.
2		| name				| string	| This is the text of the node.
3		| parentid			| int		| This is the parent's id to the node. In case of root node, this id will be 0. *Note: This needs to be specified only in case of Hierarchy data format.*
4		| href				| url		| This is a url link on the node.
5		| target			| string	| In case using the url attribute , the target can be set for the url (example, "_blank").  
5		| buttoncheck		| boolean	| Whether to show checkbox at node level. This property overrides the show_button_check property at plugin level.
5		| buttonadd			| boolean	| Whether to show add button at node level. This property overrides the show_button_add property at plugin level.
5		| buttonremove		| boolean	| Whether to show remove button at node level. This property overrides the show_button_remove property at plugin level.
5		| classnodeicon		| string	| Class to be specified for a node icon. This property overrides the class property at plugin level. The jquery-ui icons can be referred from [link](http://jquery-ui.googlecode.com/svn/tags/1.6rc5/tests/static/icons.html).