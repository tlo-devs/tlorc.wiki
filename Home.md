### Welcome to the tlorc wiki! 
Here you will find all the features available in the library and examples on how to use them.

If you do not have tlorc installed yet, just do:\
`npm install -s tlorc`

or to install it globally:\
`npm install -g tlorc`

**Here are some basic examples on how to use the library:**

_TloEventWrapper_
```js
import {TloEventWrapper} from 'tlorc';

const el = document.getElementById('foo');
const tloEvent = new TloEventWrapper(el);

tloEvent.throttle('scroll', () => {
  // code here
});
```

_TloHttp_
```js
import {TloHttp} from 'tlorc';

const http = new TloHttp();
http.get('https://jsonplaceholder.typicode.com/todos/1')
  .then(data => {
    // code here
});
```
