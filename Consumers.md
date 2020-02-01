# Consumer Methods

Consumer methods (also known as *eager* methods) do not return the current instance and thus chaining methods will not work as expected. They loop through the iterator and either return the resulting array (as is the case with `collect`) or their perform some other action using the passed parameter(s).

### collect
```js
.collect(): any[]
```
`collect` is used to iterate over the iterable and return an array of values. An array will always be returned, but it may be empty.

### forEach
```js
.forEach(func: (val?: any, index?: number) => void): void
```
`forEach` iterates over an array, applying the function provided to each value. 
This may be preferable to a simpler `for` loop as it keeps with the same coding style and also provides the index.

### find
```js
.find(func: (val?: any, index?: number) => boolean): any
```
`find` iterates over an array, finding where the function returns true for a given value. The first instance of this will be the return value.

### reduce
```js
.reduce<T>(func: (accumulator?: T, currentValue?: any, index?: number) => T, initialValue: T): any
```
`reduce` acts similarly to `Array.prototype.reduce` except the `initialValue` parameter is not optional. This is because it can only be optional if array length can be checked. As this is not possible without first iterating over it, this is not allowed.

As a note, it is not extremely difficult to iterate simply for the first value, this would expect the user to know that their `filter` did not result in an empty array (as an error would be thrown in such a case), which is not a practical expectation.