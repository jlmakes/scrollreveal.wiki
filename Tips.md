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
***

More coming soon...

***

### Recommended Next: Quirks →