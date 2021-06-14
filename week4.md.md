# CSS Form w3school.com
## CSS Pseudo-classes
A pseudo-class is used to define a special state of an element.  

For example, it can be used to:  

Style an element when a user mouses over it  
Style visited and unvisited links differently  
Style an element when it gets focus
*  Hover on <div>
An example of using the :hover pseudo-class on a <div> element:
```CSS
div:hover {
  background-color: blue;
}
```
***
-  Simple Tooltip Hover
Hover over a <div> element to show a <p> element (like a tooltip):
```CSS
p {
  display: none;
  background-color: yellow;
  padding: 20px;
}

div:hover p {
  display: block;
}
```
***
*  CSS - The :lang Pseudo-class
The :lang pseudo-class allows you to define special rules for different languages.  

In the example below, :lang defines the quotation marks for <q> elements with lang="no":
```CSS
<html>
<head>
<style>
q:lang(no) {
  quotes: "~" "~";
}
</style>
</head>
<body>

<p>Some text <q lang="no">A quote in a paragraph</q> Some text.</p>

</body>
</html>
```
***
## CSS Opacity / Transparency
### Transparent Image
   he opacity property can take a value from 0.0 - 1.0. The lower value, the more transparent