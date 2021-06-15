# CSS Responsive From [w3school](https://www.w3schools.com/css/css_rwd_intro.asp)
## RWD(Responsive web desinged) intro
這個是響應式的網站設計，根據不同裝置做出不同顯示方式
主要是用下面的方式:
```
<meta name="viewport" content="width=device-width, initial-scale=1.0">
@media only screen and (max-width: 600px) {
  /* For tablets: */
//響應式的變化寫在裡面
}
@media only screen and (max-width: 768px) {
  /* For desktop: */
//響應式的變化寫在裡面
}
```
前面的@media是專門給手機，平板，有螢幕用的。
也有@printer不過很少用
***
## RWD(Responsive Web Design) - The Viewport
HTML5 introduced a method to let web designers take control over the viewport, through the ```<meta>``` tag.

You should include the following ```<meta>``` viewport element in all your web pages:

```<meta name="viewport" content="width=device-width, initial-scale=1.0">```  
This gives the browser instructions on how to control the page's dimensions and scaling.  

The ```width=device-width``` part sets the width of the page to follow the screen-width of the device (which will vary depending on the device).  

The ```initial-scale=1.0``` part sets the initial zoom level when the page is first loaded by the browser.

Here is an example of a web page without the viewport meta tag, and the same web page with the viewport meta tag: