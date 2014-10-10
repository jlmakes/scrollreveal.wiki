Defaults
--------
All animations use the default configuration, unless otherwise overwritten by keywords inside a `data-sr` attribute. Let’s take a look at the entire scrollReveal.js default config object.

```JavaScript
var config = {

  enter:    'bottom',
  move:     '8px',
  over:     '0.6s',
  wait:     '0s',
  easing:   'ease',
  scale:    { direction: 'up', power: '5%' },
  opacity:  0,
  mobile:   false,
  reset:    false,
  viewport: window.document.documentElement,
  delay:    'once',
  vFactor:   0.60,
  complete: function( el ) {}
}
```
#### How to Use
Just pass your `config` object to the scrollReveal constructor.
```html
<!DOCTYPE html>
<html>
  <body>  

    <!-- All your stuff up here... -->

    <script src='/js/scrollReveal.min.js'></script>
    <script>

      var config = {

        easing: 'hustle',
        reset:  true,
        delay:  'onload',
        vFactor: 0.90
      }

      window.sr = new scrollReveal( config );

    </script>
  </body>
</html>
```

Taking a Closer Look
--------------------
#### Opacity
* `config.opacity` sets the starting opacity of your reveal animations.

#### Mobile
* `true` enables reveal animations on mobile devices.
* `false` disables reveal animations on mobile devices.

#### Reset
#### Viewport
#### Delay
#### vFactor

***

### Recommended Next: [Tips →](https://github.com/julianlloyd/scrollReveal.js/wiki/Tips)