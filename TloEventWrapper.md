**TloEventWrapper** is a DOM event handler. It helps manage the events in an elegant way and provides useful methods for common operations such as **debounce**.

**Scroll to the bottom of the page for type definitions.**
***
### Getting started

```js
import {TloEventWrapper} from "tlorc";

// Get the element you want to attach the wrapper to
const homeEl = document.getElementById('home');
// Create a new wrapper with the element
const homeWrapper = new TloEventWrapper(homeEl);
```

***
### Constructor

`new TloEventWrapper(element: HTMLElement | Window)`

The constructor has 1 required argument - the element the events will be connected to.

***
### Methods 
All instance methods return their TloEventWrapper instance (`this`), meaning it is possible to chain them.


_Example_
```ts
const wrapper = new TloEventWrapper(window);
wrapper
  .add(['mousedown', 'keypress'], () => /*...*/)
  .throttle('resize', () => /*...*/);
```

* **add**

Adds standard event listeners.

`TloEventWrapper.prototype.add(types: TloEventTypeParameter, callback: (event: Event) => void) => TloEventWrapper`


_Example_
```ts
const appEl = document.getElementById('app');
const appWrapper = new TloEventWrapper(appEl);
appWrapper.add({type: 'keypress', useCapture: true}, event => {
  console.log(event);
});
```

* **throttle**

Adds event listeners which will only trigger the callback once every specified amount of time (default is 100ms).

`TloEventWrapper.prototype.throttle(types: TloEventTypeParameter, callback: (event: Event) => void, throttleTime = 100) => TloEventWrapper`


_Example_
```ts
const windowWrapper = new TloEventWrapper(window);
windowWrapper.throttle('resize', () => {
  console.log(window.innerWidth);
}, 150);
```

* **debounce**

Adds event listeners which will only trigger after the events stop emitting for a specified amount of time (default is 200ms).

`TloEventWrapper.prototype.debounce(types: TloEventTypeParameter, callback: (event: Event) => void, debounceTime = 200) => TloEventWrapper`


_Example_
```ts
const userInputEl = document.getElementsByClassName('user-input')[0];
const sideToggleWrapper = new TloEventWrapper(userInputEl);
sideToggleWrapper.debounce('keypress', event => {
  console.log(event);
});
```

* **remove**

Removes specified event listeners.

`TloEventWrapper.prototype.remove(types: string | Array<string>) => TloEventWrapper`


_Example_
```ts
new TloEventWrapper(window)
  .add('click', () => /*...*/)
  .remove('click');
```

* **removeAll**

Removes all event listeners added to the element via this TloEventWrapper instance.

`TloEventWrapper.prototype.removeAll() => TloEventWrapper`


_Example_
```ts
const windowWrapper = new TloEventWrapper(window)
  .add([{type: 'mousedown', useCapture: true}, {type: 'keypress', useCapture: true}], () => /*...*/)
  .throttle('resize', () => /*...*/)

setTimeout(()= > windowWrapper.removeAll(), 20000);
```

***
### Type definitions

| name | type |
| --- | --- |
| `TloEventTypeParameter` | `string or Array<string> or TloTypeWithOptions or Array<TloTypeWithOptions>` |
| `TloTypeWithOptions` | `{ type: string, useCapture?: boolean }` |