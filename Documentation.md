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

### Methods
S.No. 	| Method Name		| Parameter		| Description
--------|-------------------|---------------|--------------------------
1		| Expand			| 				| Expands the root node.
2		| Collapse			| 				| Collapse the root node.
3		| Toggle			| 				| Toggles the root node.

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
12		| onselectednode			| function(id, node, sender)				| this event is fired when a node is selected from the tree. The parameter "id" is the unique identifier on the noe, "node" in this function is the selected node element in the tree and "sender" is the event object.
13		| onbeforeaddnode			| function(id, node, sender)				| this event is fired before a node is added. The parameter "id" is the unique identifier on the noe, "node" in this function is the selected node element in the tree and "sender" is the event object.
14		| onafteraddnode			| function(id, node, sender)				| this event is fired after a node is added. The parameter "id" is the unique identifier on the noe, "node" in this function is the selected node element in the tree and "sender" is the event object.
15		| onbeforeremovenode		| function(id, node, sender)				| this event is fired before a node is removed. The parameter "id" is the unique identifier on the noe, "node" in this function is the selected node element in the tree and "sender" is the event object.
16		| onafterremovenode			| function(id, node, sender)				| this event is fired after a node is removed. The parameter "id" is the unique identifier on the noe, "node" in this function is the selected node element in the tree and "sender" is the event object.
17		| onaddnode					| function(id, node, sender)				| this event is fired when is node is to be added. The parameter "id" is the unique identifier on the noe, "node" in this function is the selected node element in the tree and "sender" is the event object.
18		| onremovenode				| function(id, node, sender)				| this event is fired when a node is to be removed. The parameter "id" is the unique identifier on the noe, "node" in this function is the selected node element in the tree and "sender" is the event object.
19		| onnodecheckselected		| function(id, node, sender)				| this event is fired when checkbox for a node is selected. The parameter "id" is the unique identifier on the noe, "node" in this function is the selected node element in the tree and "sender" is the event object.

### Node Data-Structure
S.No. 	| Attribute Name	| Type		| Description
--------|-------------------|-----------|--------------------------
1		| id				| int		| The id of the node.
2		| name				| string	| This is the text of the node.
3		| parentid			| int		| This is the parent's id to the node. In case of root node, this id will be 0. *Note: This needs to be specified only in case of Hierarchy data format.*
4		| href				| url		| This is a url link on the node.
5		| target			| string	| In case using the url attribute , the target can be set for the url (example, "_blank").  
6		| buttoncheck		| boolean	| Whether to show checkbox at node level. This property overrides the show_button_check property at plugin level.
7		| buttonadd			| boolean	| Whether to show add button at node level. This property overrides the show_button_add property at plugin level.
8		| buttonremove		| boolean	| Whether to show remove button at node level. This property overrides the show_button_remove property at plugin level.
9		| classnodeicon		| string	| Class to be specified for a node icon. This property overrides the class property at plugin level. The jquery-ui icons can be referred from [link](http://jquery-ui.googlecode.com/svn/tags/1.6rc5/tests/static/icons.html).
10		| isdisabled		| boolean	| Specifies whether to disable the checkbox. This attribute can only be used along with buttoncheck attribute.
11		| ischecked		| boolean	| Specifies whether to check/uncheck the checkbox. This attribute can only be used along with buttoncheck attribute.
12		| tooltip		| string	| Sets the tooltip for the node.

### Examples of Input Data to Tree
1. JSON - Linear
```
[
    {
        "root": [
            {
                "id": 1,
                "name": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
                "parentid": 0,
                "href": "http://google.com"
            },
            {
                "id": 2,
                "name": "Proin dignissim commodo elit, quis pretium metus volutpat at.",
                "parentid": 1
            },
            {
                "id": 3,
                "name": "Quisque tempor dui in magna ullamcorper ornare.",
                "parentid": 1
            },
            {
                "id": 4,
                "name": "Morbi malesuada lorem dignissim sapien molestie varius.",
                "parentid": 2
            },
            {
                "id": 5,
                "name": "Integer et justo ac nunc viverra elementum vitae at eros.",
                "parentid": 3
            },
            {
                "id": 6,
                "name": "In feugiat ante sit amet orci pulvinar sit amet vehicula enim ornare.",
                "parentid": 4
            },
            {
                "id": 7,
                "name": "Cras at orci turpis, sed sodales velit.",
                "parentid": 0
            },
            {
                "id": 8,
                "name": "Cras scelerisque urna vel mi condimentum ac feugiat libero iaculis.",
                "parentid": 7
            },
            {
                "id": 9,
                "name": "Ut pharetra sem non est facilisis iaculis.",
                "parentid": 7
            },
            {
                "id": 10,
                "name": "Praesent venenatis ante iaculis enim semper iaculis.",
                "parentid": 1
            }
        ]
    }
]
```
2. JSON - Hierarchy
```
[
    {
        "root": [
            {
                "id": 1,
                "name": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
                "href": "http://google.com",
                "childnodes": [
                    {
                        "id": 2,
                        "name": "Proin dignissim commodo elit, quis pretium metus volutpat at.",
                        "childnodes": [
                            {
                                "id": 4,
                                "name": "Morbi malesuada lorem dignissim sapien molestie varius.",
                                "childnodes": [
                                    {
                                        "id": 6,
                                        "name": "In feugiat ante sit amet orci pulvinar sit amet vehicula enim ornare."
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "id": 3,
                        "name": "Quisque tempor dui in magna ullamcorper ornare.",
                        "childnodes": [
                            {
                                "id": 5,
                                "name": "Integer et justo ac nunc viverra elementum vitae at eros."
                            }
                        ]
                    },
                    {
                        "id": 10,
                        "name": "Praesent venenatis ante iaculis enim semper iaculis.",
                        "childnodes": null
                    }
                ]
            },
			{
                "id": 7,
                "name": "Cras at orci turpis, sed sodales velit.",
                "childnodes": [
                    {
                        "id": 8,
                        "name": "Cras scelerisque urna vel mi condimentum ac feugiat libero iaculis."
                    },
                    {
                        "id": 9,
                        "name": "Ut pharetra sem non est facilisis iaculis."
                    }
                ]
            }
        ]
    }
]
```
3. XML - Linear
```
<root>
  <node id='1' name='Lorem ipsum dolor sit amet, consectetur adipiscing elit.' parentid='0' href='http://google.com' />
  <node id='2' name='Proin dignissim commodo elit, quis pretium metus volutpat at.' parentid='1' />
  <node id='3' name='Quisque tempor dui in magna ullamcorper ornare.' parentid='1' buttonadd='false'/>
  <node id='4' name='Morbi malesuada lorem dignissim sapien molestie varius.' parentid='2' buttonremove='false'/>
  <node id='5' name='Integer et justo ac nunc viverra elementum vitae at eros.' parentid='3' />
  <node id='6' name='In feugiat ante sit amet orci pulvinar sit amet vehicula enim ornare.' parentid='4' />
  <node id='7' name='Cras at orci turpis, sed sodales velit.' parentid='0' buttoncheck='true' buttonadd='false' buttonremove='false' classnodeicon='ui-icon-star'/>
  <node id='8' name='Cras scelerisque urna vel mi condimentum ac feugiat libero iaculis.' parentid='7' href='https://github.com' target='_blank' />
  <node id='9' name='Ut pharetra sem non est facilisis iaculis.' parentid='7' classnodeicon='ui-icon-lightbulb' buttoncheck='true'/>
  <node id='10' name='Praesent venenatis ante iaculis enim semper iaculis.' parentid='1' buttoncheck='true' isdisabled='true' />
</root>
```
4. XML - Hierarchy
```
<root>
  <node id='1' name='Lorem ipsum dolor sit amet, consectetur adipiscing elit.' href='http://google.com'>
    <node id='2' name='Proin dignissim commodo elit, quis pretium metus volutpat at.'>
      <node id='4' name='Morbi malesuada lorem dignissim sapien molestie varius.'>
        <node id='6' name='In feugiat ante sit amet orci pulvinar sit amet vehicula enim ornare.'></node>
      </node>
    </node>
    <node id='3' name='Quisque tempor dui in magna ullamcorper ornare.'>
      <node id='5' name='Integer et justo ac nunc viverra elementum vitae at eros.'></node>
    </node>
    <node id='10' name='Praesent venenatis ante iaculis enim semper iaculis.'></node>
  </node>
  <node id='7' name='Cras at orci turpis, sed sodales velit.'>
    <node id='8' name='Cras scelerisque urna vel mi condimentum ac feugiat libero iaculis.'></node>
    <node id='9' name='Ut pharetra sem non est facilisis iaculis.'></node>
  </node>
</root>
```