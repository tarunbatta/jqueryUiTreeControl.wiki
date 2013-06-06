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
S.No. | Name of Event          | Signature                               |Details
------|------------------------|-----------------------------------------|----------------------------------------------------------------------------------------------------------------------
  1   | onstart                | function()                              |this event is fired on the start of the plugin.
  2   | onprocessingstart      | function()                              |this event is fired before the processing of data is to be started. At this stage the data is fetched from the source.
  3   | onbeforedataconversion | function()                              | this event is fired before the data is converted into internal format.
  4   | onafterdataconversion  | function()                              | this event is fired after the data is converted into internal format.
  5   | onprocessingcomplete   | function()                              | this event is fired after the processing of data is complete.
  6   | onrenderstart          | function()                              | this event is fired at the start of the tree rendering.
  7   | onbeforenodeinsert     | function(node)                          | this event is fired before a node is inserted in the tree. The parameter "node" in this function is the node object to be added to the tree.
  8   | onafternodeinsert      | function(node)                          | this event is fired after a node is inserted in the tree. The parameter "node" in this function is the node object to be added to the tree.
  9   | onrendercomplete       | function()                              | this event is fired at the when rendering the tree is complete.
  10  | onend                  | function()                              | this event is fired at the end of the plugin.
  11  | onprocessingerror      | function(xhr, ajaxOptions, thrownError) | this event is fired when an error has been encountered while fetching data for the tree. The parameter, "xhr" is the XmlHttpRequest object; and "ajaxOptions" is the ajax options object; and "thrownError" is the error object.
  12  | onselectednode         | function(node, sender)                  | this event is fired when a node is selected from the tree. The parameter "node" in this function is the selected node element in the tree. The parameter "sender" is the event object.