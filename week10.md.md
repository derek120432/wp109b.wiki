# JS From [w3school](https://www.w3schools.com/js/js_window.asp)  
## Window Size
Two properties can be used to determine the size of the browser window.  

Both properties return the sizes in pixels:  

* window.innerHeight - the inner height of the browser window (in pixels)
* window.innerWidth - the inner width of the browser window (in pixels)  

For Internet Explorer 8, 7, 6, 5:

* document.documentElement.clientHeight
* document.documentElement.clientWidth  
or
* document.body.clientHeight
* document.body.clientWidth
A practical JavaScript solution (covering all browsers):  
```JS
var w = window.innerWidth
|| document.documentElement.clientWidth
|| document.body.clientWidth;

var h = window.innerHeight
|| document.documentElement.clientHeight
|| document.body.clientHeight;
```
***
## Other Window Methods
Some other methods:

* ```window.open()``` - open a new window
* ```window.close()``` - close the current window  
* ```window.moveTo()``` - move the current window
* ```window.resizeTo()``` - resize the current window
***
## Window Screen
The window.screen object can be written without the window prefix.

Properties:

* ```screen.width```
* ```screen.height```
* ```screen.availWidth```
* ```screen.availHeight```
* ```screen.colorDepth```
* ```screen.pixelDepth```
***
## Window Location
The window.location object can be written without the window prefix.

Some examples:

* ```window.location.href ```returns the href (URL) of the current page
* ```window.location.hostname``` returns the domain name of the web host
* ```window.location.pathname ```returns the path and filename of the current page
* ```window.location.protocol ```returns the web protocol used (http: or https:)
* ```window.location.assign()``` loads a new document
