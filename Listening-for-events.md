# Listening for events 

All events are broadcast using **radio.js**, using an event of _"streamer"_

Events can be distinguished using the originating button id, contained in a property of "event" 

Search bars will broadcast an event with a value property "value" which contains the current text input value

Toggle buttons will broadcast an event with a state property "state" which contains the current state (1/0) of the toggle
button

```javascript
radio("streamer").subscribe(function (x) {
 if (x.value) { write(" - value " + x.value); }
 if (x.state) { write(" - state " + x.state); }
 write("<b>button clicked</b> " + x.event)
})

```

 