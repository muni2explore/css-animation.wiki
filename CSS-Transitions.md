CSS Transitions is a module of CSS that lets you create gradual transitions between the values of specific CSS properties. The behavior of these transitions can be controlled by specifying their timing function, duration, and other attributes.

## Properties
1. transition
2. transition-delay
3. transition-duration
4. transtion-property
5. transition-timing-function

CSS transitions provide a way to control animation speed when changing CSS properties. Instead of having property changes take effect immediately, you can cause the changes in a property to take place over a period of time. For example, if you change the color of an element from white to black, usually the change is instantaneous. With CSS transitions enabled, changes occur at time intervals that follow an acceleration curve, all of which can be customized.

Animations that involve transitioning between two states are often called implicit transitions as the states in between the start and final states are implicitly defined by the browser.

![CSS Transistions](https://mdn.mozillademos.org/files/4529/TransitionsPrinciple.png)

CSS transitions let you decide which properties to animate (by listing them explicitly), when the animation will start (by setting a delay), how long the transition will last (by setting a duration), and how the transition will run (by defining a timing function, e.g. linearly or quick at the beginning, slow at the end).

[list of animatable properties ](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_animated_properties)

## transition-timing-function
Specifies a function to define how intermediate values for properties are computed. Timing functions determine how intermediate values of the transition are calculated. Most timing functions can be specified by providing the graph of the corresponding function, as defined by four points defining a cubic bezier. You can also choose easing from Easing Functions Cheat Sheet.

```css
div {
    transition: <property> <duration> <timing-function> <delay>;
}
```

```css
.box {
    border-style: solid;
    border-width: 1px;
    display: block;
    width: 100px;
    height: 100px;
    background-color: #0000FF;
    -webkit-transition: width 2s, height 2s, background-color 2s, -webkit-transform 2s;
    transition: width 2s, height 2s, background-color 2s, transform 2s;
}

.box:hover {
    background-color: #FFCCCC;
    width: 200px;
    height: 200px;
    -webkit-transform: rotate(180deg);
    transform: rotate(180deg);
}
```
If any property's list of values is shorter than the others, its values are repeated to make them match. For example:
```css
div {
  transition-property: opacity, left, top, height;
  transition-duration: 3s, 5s;
}
```
This is treated as if it were:
```css
div {
  transition-property: opacity, left, top, height;
  transition-duration: 3s, 5s, 3s, 5s;
}
```

```css
a {
  color: #fff;
  background-color: #333;
  transition: all 1s ease-out;
}

a:hover,
a:focus {
  color: #333;
  background-color: #fff;
}
```
```html
<nav>
  <a href="#">Home</a>
  <a href="#">About</a>
  <a href="#">Contact Us</a>
  <a href="#">Links</a>
</nav>
```
[Example Demo](https://codepen.io/anon/pen/WOEpva)

[Javascript Example Demo](http://jsfiddle.net/9h261pzo/291/)
## transition
The transition CSS property is a shorthand property for transition-property, transition-duration, transition-timing-function, and transition-delay.
```css
#box {
    background-color: #e4f0f5;
    color: #000;
    padding: 1rem;
    border-radius: .5rem;
    font: 1em monospace;
    width: 100%;
    transition: margin-right 2s
}

#outer-container:hover>#box {
    background-color: #909;
    color: #fff;
    margin-right: 40%
}




transition: margin-right 2s;
transition: margin-right 2s .5s;
transition: margin-right 2s ease-in-out;
transition: margin-right 2s ease-in-out .5s;
transition: margin-right 2s, color 1s;
transition: all 1s ease-out;
```


[Example Demo](https://interactive-examples.mdn.mozilla.net/pages/css/transition.html) 