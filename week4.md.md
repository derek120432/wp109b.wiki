# CSS Form [w3school](https://www.w3schools.com/default.asp)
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
### Transparent Hover Effect
The opacity property is often used together with the :hover selector to change the opacity on mouse-over:
```CSS
img {
  opacity: 0.5;
}

img:hover {
  opacity: 1.0;
}
```
### Text in Transparent Box
```CSS
<html>
<head>
<style>
div.background {
  background: url(klematis.jpg) repeat;
  border: 2px solid black;
}

div.transbox {
  margin: 30px;
  background-color: #ffffff;
  border: 1px solid black;
  opacity: 0.6;
}

div.transbox p {
  margin: 5%;
  font-weight: bold;
  color: #000000;
}
</style>
</head>
<body>

<div class="background">
  <div class="transbox">
    <p>This is some text that is placed in the transparent box.</p>
  </div>
</div>

</body>
</html>
```