Making Sure Your Elements Load Hidden
---
The nature of JavaScript, is that it runs after the request payload has returned… and often, after the browser has already begun rendering content. This means, your elements *may be visible for a brief moment* before scrollReveal can run and apply the initial styles.

####It’s Easy

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title> Foo </title>
    
    <style> [data-sr] { visibility: hidden; } </style>

  </head>
  <body>

    <div data-sr> I will load hidden! </div>

  </body>
</html>
```
>**Note:** It’s important to embed `[data-sr] { visibility: hidden; }` at the top of your document—*not just inside a linked CSS file*, otherwise your elements may still be visible momentarily while the client waits to receive and apply your CSS file(s).

***

More coming soon...

***

### Recommended Next: Quirks →