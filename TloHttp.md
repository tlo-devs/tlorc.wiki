**TloHttp** is a promise based http client built on the fetch API.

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

The constructor has 1 optional argument being the headers of its instance. If you want to have the same headers for every request done with this instance of TloHttp, all you have to do is to add an instance of Headers to the constructor.

***
### Properties

* **headers**

A getter for the instance headers. If not set manually in the constructor, it has a default value for the Content-Type header - "application/json".

`TloHttp.prototype.headers: Headers`

_Example_
```ts
console.log(new TloHttp().headers.get('Content-Type')); // logs "application/json";
```

***
### Methods

Every request method has two instance methods in TloHttp - one is only for the response body, the other one for full response.

_Example_
```ts
import {TloHttp} from 'tlorc';

const http = new TloHttp();
const url = 'https://jsonplaceholder.typicode.com/todos/1';

http.get(url).then(data => console.log(data)); // logs only the response body
http.get$Full(url).then(res => console.log(res)); // logs the full response object
```

* **get & get$Full**

`TloHttp.prototype.get<T = {}>(url: RequestInfo, options?: TloHttpOptions) => Promise<T>`\
`TloHttp.prototype.get$Full<T = {}>(url: RequestInfo, options?: TloHttpOptions) => Promise<TloFullResponse<T>>`

* **post & post$Full**

`TloHttp.prototype.post<T = {}, U = {}>(url: RequestInfo, body: U, options?: TloHttpOptions) => Promise<T>`\
`TloHttp.prototype.post$Full<T = {}, U = {}>(url: RequestInfo, body: U, options?: TloHttpOptions) => Promise<TloFullResponse<T>>`

* **put & put$Full**

`TloHttp.prototype.put<T = null, U = {}>(url: RequestInfo, body: U, options?: TloHttpOptions) => Promise<T>`\
`TloHttp.prototype.put$Full<T = null, U = {}>(url: RequestInfo, body: U, options?: TloHttpOptions) => Promise<TloFullResponse<T>>`

* **patch & patch$Full**

`TloHttp.prototype.patch<T = {}, U = {}>(url: RequestInfo, body: U, options?: TloHttpOptions) => Promise<T>`\
`TloHttp.prototype.patch$Full<T = {}, U = {}>(url: RequestInfo, body: U, options?: TloHttpOptions) => Promise<TloFullResponse<T>>`

* **delete & delete$Full**

`TloHttp.prototype.delete<T = null>(url: RequestInfo, options?: TloHttpOptions) => Promise<T>`\
`TloHttp.prototype.delete$Full<T = null>(url: RequestInfo, options?: TloHttpOptions) => Promise<TloFullResponse<T>>`

