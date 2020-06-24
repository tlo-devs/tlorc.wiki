**TloHttp** is a promise based http client built on the fetch API.

**Scroll to the bottom of the page for type definitions.**
***
### Getting started

```ts
import {TloHttp} from 'tlorc';

// Create a new TloHttp instance
const http = new TloHttp();
// Make a request and log the response body
http.get('https://jsonplaceholder.typicode.com/todos/1')
  .then(data => console.log(data));
```

***
### Constructor

`new TloHttp(headers?: Headers)`