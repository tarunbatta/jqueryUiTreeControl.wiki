Welcome to the jqueryui_btechco_tree wiki!!

### Introduction
We all know that [jQuery-ui](http://jqueryui.com/) being a popular rendering framework supports only basic controls. Many of the controls that we use in web domain are still missing. Once such control is tree control and In order to expand the control set of jQuery-ui, this tree control is created which is compatible with jQuery-ui.

### Important links
1. [Documentation] (https://github.com/btechco/jqueryui_btechco_tree/wiki/Documentation)
2. [Bugs] (https://github.com/btechco/jqueryui_btechco_tree/wiki/Bugs)
3. [Feature Request] (https://github.com/btechco/jqueryui_btechco_tree/wiki/Feature-Request)

### How to use
1. Add jQuery file in your solution.
2. Add jQuery-ui files in your solution.
3. Add jquery.btechco.tree.js plugin in your solution.
4. Enjoy.

###  Example
1. Create a div which would be containing your tree control,
```
    <div id="treeview">
    </div>
```
2. Case where you want to populate the tree with a local json/xml object. Define your variable and set the dataset proberty of the plugin,
```
 var data_obj = [{
            "root": [
                {
                    "id": 1,
                    "name": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
                    "parentId": 0,
                    "href": "http://google.com"
                },
                {
                    "id": 2,
                    "name": "Proin dignissim commodo elit, quis pretium metus volutpat at.",
                    "parentId": 1
                },
                {
                    "id": 3,
                    "name": "Quisque tempor dui in magna ullamcorper ornare.",
                    "parentId": 1
                },
                {
                    "id": 4,
                    "name": "Morbi malesuada lorem dignissim sapien molestie varius.",
                    "parentId": 2
                },
                {
                    "id": 5,
                    "name": "Integer et justo ac nunc viverra elementum vitae at eros.",
                    "parentId": 3
                },
                {
                    "id": 6,
                    "name": "In feugiat ante sit amet orci pulvinar sit amet vehicula enim ornare.",
                    "parentId": 4
                },
                {
                    "id": 7,
                    "name": "Cras at orci turpis, sed sodales velit.",
                    "parentId": 5
                },
                {
                    "id": 8,
                    "name": "Cras scelerisque urna vel mi condimentum ac feugiat libero iaculis.",
                    "parentId": 7
                },
                {
                    "id": 9,
                    "name": "Ut pharetra sem non est facilisis iaculis.",
                    "parentId": 7
                },
                {
                    "id": 10,
                    "name": "Praesent venenatis ante iaculis enim semper iaculis.",
                    "parentId": 1
                }
            ]
        }];

        $("#treeview").btechcotree({
            containerid: "treeview"
            , dataset: data_obj
            , datatype: $treedatatype.Json
            , dataformat: $treedataformat.Linear
        });
```
3. Case where you need to fetch the data from a remote location of file. Use the url property to provide the location of your json/xml data object,
```
        $("#treeview").btechcotree({
            containerid: "treeview"
            , url: "data_hierarchy.xml" // or you can provide the service url
            , datatype: $treedatatype.Xml
            , dataformat: $treedataformat.Hierarchy
            , collapse_carat_class: "ui-icon-circle-plus"
            , expand_carat_class: "ui-icon-circle-minus"
            , item_carat_class: "ui-icon-clipboard"
            , collapse_tree: false
            , node_highlight: "ui-state-highlight"
            , add_node_class: "ui-icon-plusthick"
            , remove_node_class: "ui-icon-minusthick"
            , show_node_add: true
            , show_node_remove: true
            , node_remove_message: "Are you sure?"
        });
```