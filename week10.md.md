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