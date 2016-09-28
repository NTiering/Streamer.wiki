# Dropdowns

A drop down is a special kind of panel. It can hold any number of buttons, and the last one clicked is displayed

```javascript 
var s = window.str.streamer();
$("#page-dropdown").html(s.addPanel('page-dropdown-panel', // make a panel ..
[ // add an array of buttons ....
    s.addButton(
        'page-dropdown-panel-save',
        'Save', 
        'save button'),

    s.addDropdown("page-dropdown-panel-dropdown",
        [
            s.addButton("panel-dropdown-left", "<span class='glyphicon glyphicon-align-left' aria-hidden='true'></span>", "Left align"),
            s.addButton("panel-dropdown-center", "<span class='glyphicon glyphicon-align-center' aria-hidden='true'></span>", "Center align"),
            s.addButton("panel-dropdown-right", "<span class='glyphicon glyphicon-align-right' aria-hidden='true'></span>", "Right align")
        ]),

    s.addButton(
        'page-dropdown-panel-off',
        'off', 
        'This is an off button'),
]
).html);
```