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

* **TloEventWrapper**

`new TloEventWrapper(element: HTMLElement | Window)`\
The constructor has 1 required argument - the element the events will be connected to.


* **add**

`TloEventWrapper.prototype.add(types: TloEventTypeParameter)`

```ts
const appEl = document.getElementById('app');
const appWrapper = new TloEventWrapper(appEl);
appWrapper.add('scroll', event => {
  console.log(event);
});
```

***
### Type definitions

| name | type |
| --- | --- |
| `TloEventTypeParameter` | `string or Array<string> or TloTypeWithOptions or Array<TloTypeWithOptions>` |
| `TloTypeWithOptions` | `{ type: string, useCapture: boolean }` |