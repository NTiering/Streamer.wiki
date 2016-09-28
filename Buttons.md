# Buttons 

Buttons are the most basic control, they must have a unique id, and can contain any html

Buttons must be contained within a panel

## Button with text
 ```html
<div id="page-simple"></div>
``` 

 ```javascript
 var s = window.str.streamer();
   $("#page-simple").html(s.addPanel('page-top-panel', 
    [ 
    s.addButton(   // simple button
     "page-top-panel-save", // unique name for this button
     "Save", // text to show
     "This is a save button"), // tooltip
  ]
  ).html);
```
## Button with html
 ```html
<div id="page-simple"></div>
``` 

 ```javascript
 var s = window.str.streamer();
   $("#page-simple").html(s.addPanel('page-top-panel', 
    [ 
    s.addButton(   // simple button
     "page-top-panel-save", // unique name for this button
     "<b>Save</b>", // text to show
     "This is a save button"), // tooltip
  ]
  ).html);
```


## Button with icon
 ```html
<div id="page-simple"></div>
``` 

 ```javascript
 var s = window.str.streamer();
   $("#page-simple").html(s.addPanel('page-top-panel', 
    [ 
    s.addButton(   // simple button
     "page-top-panel-save", // unique name for this button
     "<span class='glyphicon glyphicon-home' aria-hidden='true'></span>", // Icon
     "This is a save button"), // tooltip
  ]
  ).html);
```


## Toggle Buttons

Toggle buttons have an on and off state 

 ```html
<div id="page-simple"></div>
``` 

 ```javascript
 var s = window.str.streamer();
   $("#page-simple").html(s.addPanel('page-top-panel', 
    [ 
    s.addToggleButton(   // simple button
     "page-top-panel-save", // unique name for this button
     "<span class='glyphicon glyphicon-home' aria-hidden='true'></span>", // Icon
     "This is a save button"), // tooltip
  ]
  ).html);
```






