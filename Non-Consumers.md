# Non-Consumer Methods
Non-consumer methods may also be called "lazy methods" as they don't do much until an "eager" or "consumer" method is called. They simply save a function for later execution.

These methods *closely* their `Array.prototype` counterparts and return the current instance in order to allow chaining.

A key difference between them and their counterparts is that their parameter list includes the value and index, but it does not provide a reference to the array. Since values are computed lazily, it would defeat the purpose to reference the new array in the parameter list.

The types are listed here in TypeScript form as that is how the class was written and so it is thus most accurate. Because it compiles to javascript, type requirements are not enforced, but it may not work properly if they are not followed.

### map
```js
.map(func: (val?: any, index?: number) => any): LazyIter
```
`map` takes in a function with optional params of the current value and the current index. Whatever is returned is passed off to the next function.

### filter
```js
.filter(func: (val?: any, index?: number) => boolean): LazyIter
```
`filter` takes in a function with optional params of the current value and the current index. If the return value is false, no other methods are tried on the current value and it is not returned as part of the array when using `collect`.

## takeWhile
```js
.takeWhile(func: (val?: any, index?: number) => boolean): LazyIter
```
`takeWhile` takes in a function with optional params of the current value and the current index. If the return value is false, no other values are looked at after this, ending the iteration.


## takeWhile
```js
.take(length: number): LazyIter
```
`take` takes in a number, denoting how many items to allow. It is simply a `takeWhile` with a function of `(_, i) => i < num`.