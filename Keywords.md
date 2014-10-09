Basics
------
What you enter into the `data-sr` attribute is parsed for specific words:

- **Keywords** that expect to be followed by a **value**. (e.g. move 50px)
- **Sugar** (optional) for fun and comprehension. (e.g. and, then, please, etc.)

***

#### Enter
The `enter` keyword controls the vector origin (direction) of your animation.

```html
<!-- Reveal with a downward motion -->
<div data-sr='enter top'> Foo </div>

<!-- The other accepted values... -->
<div data-sr='enter left'> Bar </div>
<div data-sr='enter right'> Bun </div>
<div data-sr='enter bottom'> Baz </div>
```

#### Move
The `move` keyword controls the distance (in pixels) traveled during animation.

```html
<div data-sr='move 24px'> Foo </div>
```

#### Over
The `over` keyword sets the duration (in seconds) of your animation.
```html
<div data-sr='over 0.6s'> Foo </div>
<div data-sr='over 1.3s'> Bar </div>
```

#### Scale
The `scale` keyword allows you to change your elements size during reveal animations.

```html
<!-- Scale 80% to 100% -->
<div data-sr='scale up 20%'> Foo </div>

<!-- Scale 120% to 100% -->
<div data-sr='scale down 20%'> Bar </div>
```

**Note:** Using `up` and `down` modifiers will change the scale direction (see above), but are not required; if a direction modifier is omitted, `scale` will still work, but animations will use the scale direction specified in configuration (`up` by default).

```html
<!-- Scale 80% to 100% -->
<div data-sr='scale 20%'> Baz </div>
```

#### Wait
The `wait` keyword delays the start of reveal animations.

```html
<div data-sr='wait 0.5s'> Foo </div>
```
**Note:** Specifying an animation delay will delay that elements animation *once* by default. You can configure different behavior, such as delay every time or only on page load. (See [Configuration])

#### Reset
The `reset` keyword controls whether or not reveal animations replay.

```html
<!-- Reveals each time it becomes visible -->
<div data-sr='reset'> Foo </div>

<!-- Reveals only once -->
<div data-sr='no reset'> Bar </div>
```

***

Easing
------
Both `move` and `scale` keywords can be replaced with **Easing Keywords** for added control.

##### You can use…

- `ease`
- `ease-in`
- `ease-in-out`
- `ease-out`
- `hustle`

```html
<!-- Using easing with move -->
<div data-sr='move 50px'> Foo </div>
<div data-sr='ease-in 50px'> Bar </div>

<!-- Using easing with scale -->
<div data-sr='scale 30%'> Bun </div>
<div data-sr='hustle 30%'> Baz </div>
<div data-sr='ease down 20%'> Boo </div>
```

Chaining Keywords
-----------------
You can combine any keywords together to create (and easily manage) dynamic reveal animation effects.

```html
<!-- Can you imagine what this looks like? -->
<div data-sr='scale up 30% after 0.2s'> Foo </div>
<div data-sr='scale up 25% after 0.4s'> Bar </div>
<div data-sr='scale up 20% after 0.6s'> Bun </div>
<div data-sr='scale up 15% after 0.8s'> Baz </div>
```

#### Sugar (optional)
You can safely use various words (and commas) in your declarations for more readable language.

- `from`
- `the`
- `and`
- `then`
- `but`
- `with`
- `please`

```html
<!-- Putting it all together... -->
<div data-sr='wait 0.5s, then enter bottom and hustle 50px over 2s'> Foo </div>
<div data-sr='enter from the top and scale up 30% over 1.5s please'> Bar </div>
```

***

### Recommended Next: [Configuration →](https://github.com/julianlloyd/scrollReveal.js/wiki/Configuration)