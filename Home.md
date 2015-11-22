Welcome to the JavaScriptStopWatch wiki!

This page collects some ideas, tricks and tips for creating the Stopwatch.

### Javascript Objects in use

Date object: 
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date
* Date().now() is equivalent to Date().getTime() - both return the the numeric value corresponding to the current time - the number of milliseconds elapsed since 1 January 1970 00:00:00 UTC.

Math object: 
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math
* Math.round(number) returns the value of a number rounded to the nearest integer.

### Notes on JQuery UI Draggable

Prerequisites:
* JQuery and JQuery UI must be loaded before trying to use draggable.
* Draggable is set on JQuery selected DOM elements.
* The easiest way is to set an element draggable based on its class or ID.
* The style of the element(s) will most likely have to be set to some meaningful values.

Draggable Design:
* [snap](http://api.jqueryui.com/draggable/#option-snap): '.jssw' --> snap to other '.jssw' class draggable elements.
* [containment](http://api.jqueryui.com/draggable/#option-containment): "document" --> dragging only within the bounds of the specified element or region.
* [scroll](http://api.jqueryui.com/draggable/#option-scroll): false --> do not auto-scroll while dragging. This keeps the user from dragging the element to a place that was not originally intended to exist in the containing page.
* [stack](http://api.jqueryui.com/draggable/#option-stack): "body" --> automatically control the zIndex of the draggable element to bring it to the front.
* [stop](http://api.jqueryui.com/draggable/#event-stop): function( event, ui ) {this.position = ui.helper.position();} --> when the dragging stops, the function attached to the stop event runs. This function saves the div's new position to the view object.

Style Design:
* Absolute positioning: an element that is positioned absolutely is taken out of the flow and thus takes up no space when placing other elements. The absolutely positioned element is positioned relative to nearest positioned ancestor(non static). If a positioned ancestor doesn't exist, the initial container is used.

Base DIV (ancestor):
* position: absolute; 
* top: 0px; 
* left: 0px; 
* z-index: 3000; --> to try set it on top of everything else

Draggable DIV:
* position = 'absolute';
* top = "200px"; left = "40px"; --> to set the newly created instance somewhere in the middle of the page.

References:
* JQuery UI: https://jqueryui.com/draggable/
* Draggable without jQueryUI (pure HTML) : jsfiddle.net/tovic/mkUJf/0
* CSS Positioning: https://developer.mozilla.org/en-US/docs/Web/CSS/position
* CSS Positioning: http://www.w3schools.com/css/css_positioning.asp

Todos:
* Check is JQuery and JQuery UI is loaded, before running the script.

### HTML5 client-side storage
Local storage is per origin (per domain and protocol). All pages, from one origin, can store and access the same data.
In this project we need the following object: window.localStorage - stores data with no expiration date
LocalStorage is an example of a NoSQL key-value store.

Persistence design:

Serialize: 
* In most browsers, localstorage only stores strings, so we will use JSON.stringify() to convert objects to strings.
* We do not need to store the view's div in the storage. We only need the position to be able to rebuild the view. From the model, we need everything.
* The object must be saved on every user interaction.
* The object must get a unique key to be stored.

Deserialize: 
* The objects must be reloaded if change occurred in the storage.
* The storage must be queried regularly for changes, in case the change was done in a different browser window.

References:
* https://html.spec.whatwg.org/multipage/webstorage.html
* http://www.w3schools.com/html/html5_webstorage.asp
* http://www.html5rocks.com/en/tutorials/offline/storage/

### Useful stuff for possible future usage:
* MVC pattern
* observer pattern