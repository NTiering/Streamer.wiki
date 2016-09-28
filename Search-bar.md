# Search bar
Search bar is a button component that the use can enter text. Each keystroke is raised and an event

```html
 <div id="page-search"></div>
```

``` javascript
var s = window.str.streamer();
$("#page-search").html(s.addPanel('page-search-panel', // make a panel ..
[ // add an array of buttons ....
    s.addSearch("page-search-panel-search")
]
).html);
``` 
