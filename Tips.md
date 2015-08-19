Don’t Forget The Doctype
---
Since we’re using `data-` attributes, we want to specify an HTML5 doctype before our opening `html` tag. Without this, you may experience odd behavior ([#169](https://github.com/jlmakes/scrollReveal.js/issues/169#issuecomment-132464558)).
```html
<!DOCTYPE html>
<html>
  <body></body>
</html>
```
Making Sure Your Elements Load Hidden
---
The nature of JavaScript, is that it runs after the request payload has returned… and often, after the browser has already begun rendering content. This means, your elements *may be visible for a brief moment* before scrollReveal can run and apply the initial styles.

####It’s Easy

```html
<!DOCTYPE html>
<html>
  <head>
    <style> [data-sr] { visibility: hidden; } </style>
  </head>
  <body>
    <div data-sr> I will load hidden! </div>
  </body>
</html>
```
>**Note:** It’s important to embed `[data-sr] { visibility: hidden; }` at the top of your document—*not just inside a linked CSS file*—otherwise your elements may still be visible momentarily while the client waits to receive and apply your CSS file(s).

***

Add Perspective to 3D Rotations
---
As of version `2.2`, ScrollReveal supports 3d rotations. They work out of the box, but you may want to emphasize the 3d effect by applying a `perspective` property on a containing element.
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title> Bar </title>
    
    <style> .container { perspective: 1000px; } </style>

  </head>
  <body>

    <div class="container">
      <div data-sr="spin 60deg, roll 10deg"> Weeeee! </div>
      <div data-sr="spin 45deg, roll 10deg"> Waahoo! </div>
      <div data-sr="spin 30deg, roll 10deg"> Yippie! </div>
    </div>

  </body>
</html>
```