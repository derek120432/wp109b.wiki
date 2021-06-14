# JS From [w3school](https://www.w3schools.com/default.asp)
***
## JavaScript Introduction
* JavaScript Can Change HTML Content  
One of many JavaScript HTML methods is getElementById().  

The example below "finds" an HTML element (with id="demo"), and changes the element content (innerHTML) to "Hello JavaScript":  
```JS
document.getElementById("demo").innerHTML = "Hello JavaScript";
```
***
* JavaScript Can Change HTML Attribute Values  
In this example JavaScript changes the value of the src (source) attribute of an <img> tag:
```JS
<html>
<body>

<h2>What Can JavaScript Do?</h2>

<p>JavaScript can change HTML attribute values.</p>

<p>In this case JavaScript changes the value of the src (source) attribute of an image.</p>

<button onclick="document.getElementById('myImage').src='pic_bulbon.gif'">Turn on the light</button>

<img id="myImage" src="pic_bulboff.gif" style="width:100px">

<button onclick="document.getElementById('myImage').src='pic_bulboff.gif'">Turn off the light</button>

</body>
</html>
```
***
## JavaScript Where To
* The <script> Tag  
In HTML, JavaScript code is inserted between <script> and </script> tags.  
```JS
<script>
document.getElementById("demo").innerHTML = "My First JavaScript";
</script>
```
***
* JavaScript in < head >  
In this example, a JavaScript function is placed in the <head> section of an HTML page.  

The function is invoked (called) when a button is clicked:  
```JS
<html>
<head>
<script>
function myFunction() {
  document.getElementById("demo").innerHTML = "Paragraph changed.";
}
</script>
</head>
<body>

<h1>A Web Page</h1>
<p id="demo">A Paragraph</p>
<button type="button" onclick="myFunction()">Try it</button>

</body>
</html>
```
***
* JavaScript in < body >  
In this example, a JavaScript function is placed in the <body> section of an HTML page.  

The function is invoked (called) when a button is clicked:  
```JS
<html>
<body>

<h1>A Web Page</h1>
<p id="demo">A Paragraph</p>
<button type="button" onclick="myFunction()">Try it</button>

<script>
function myFunction() {
  document.getElementById("demo").innerHTML = "Paragraph changed.";
}
</script>

</body>
</html>
```