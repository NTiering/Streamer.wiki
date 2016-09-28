#Panel 
A panel is a simple container used to hold a collection of tools together. Each panel should have a unique name.

There are 2 types of panels, regular panels and sliding panels.

Sliding panels can slide back when the rightmost control is clicked 

#Regular panel
                                             

```html
<div id="page-simple"></div>
```

```javascript
var s = window.str.streamer();
$("#page-simple").html(s.addPanel('page-top-panel', // make a panel .. 
   [ s.addButton("page-top-panel-save", "Save", "This is a save button")] // add an array of buttons
).html);
```

#Sliding panel
                                             

```html
<div id="page-simple"></div>
```

```javascript
var s = window.str.streamer();
$("#page-simple").html(s.addSlidePanel('page-top-panel', // make a panel .. 
   [ s.addButton("page-top-panel-save", "Save", "This is a save button")] // add an array of buttons
).html);
```

