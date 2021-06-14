# HTML From [w3school](https://www.w3schools.com/default.asp)
## element 
```html
<html> Defines the root of an HTML document
<body> Defines the document's body
<h1> to <h6> Defines HTML headings
<p>Defines the paragraph
```
***
## Attributes
All HTML elements can have attributes  
The _href_ attribute of <a> specifies the URL of the page the link goes to  
The src attribute of <img> specifies the path to the image to be displayed  
The width and height attributes of <img> provide size information for images  
The alt attribute of <img> provides an alternate text for an image  
The style attribute is used to add styles to an element, such as color, font, size, and more  
The lang attribute of the <html> tag declares the language of the Web page  
The title attribute defines some extra information about an element  
***
## Formatting Elements
*[element](element.md)
```html
<b> - Bold text  
<strong> - Important text  
<i> - Italic text  
<em> - Emphasized text  
<mark> - Marked text  
<small> - Smaller text  
<del> - Deleted text  
<ins> - Inserted text  
<sub> - Subscript text  
<sup> - Superscript text  
```
***
## color
* RGB
```html
<h1 style="background-color:rgb(255, 99, 71);"></h1>
```  
* HEX
```html
<h1 style="background-color:#ff6347;">...</h1>
```
* HSL
```
html<h1 style="background-color:hsl(9, 100%, 64%);">...</h1>
```
* RGBA
```html
<h1 style="background-color:rgba(255, 99, 71, 0.5);">...</h1>
```
* HSLA
```
html<h1 style="background-color:hsla(9, 100%, 64%, 0.5);">...</h1>
```
***
## image
* src  
The required src attribute specifies the path (URL) to the image.  
  
Note: When a web page loads; it is the browser, at that moment, that gets the image from a web server and inserts it into the page. Therefore, make sure that the image actually stays in the same spot in relation to the web page, otherwise your visitors will get a broken link icon. The broken link icon and the alt text are shown if the browser cannot find the image.
* alt  
The required alt attribute provides an alternate text for an image, if the user for some reason cannot view it (because of slow connection, an error in the src attribute, or if the user uses a screen reader).  
  
The value of the alt attribute should describe the image:
***