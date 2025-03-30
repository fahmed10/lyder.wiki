# Reactive Variables

When you declare a variable with the `let` keyword using a name that starts with a dollar sign, Lyder will treat it as a reactive variable.
```js
let $count = 10;
```
The value assigned to a reactive variable is its initializer, or starting value. The value of a reactive variable will persist across renders of your component, and reactive variables can only be defined inside of functional components, or functions that are only called by functional components.

Reactive variables are updated when they are assigned to, which then results in an immediate re-render of the component that variable is defined on:
```js
$count++; // Increases count by 1
$count *= 2; // Doubles count
$count = 5; // Sets count to 5
```

You can also declare multiple reactive variables in a single `let` expression, and declare reactive variables without an initializer (which makes the initial value `undefined`).
```js
let $x = 2, $text = "";
let $data;
```