# Misc

### clone
```js
.clone(): LazyIter
```
In order to allow chaining, `clone` will create a new instance of `LazyIter` and copy over the functions previously added. The array is not cloned because `LazyIter` does not mutate the array and so it is not a concern. 

This is to allow a pattern of lazy iteration where lazyIter methods would instead return a new iterable with the new methods instead of mutating the original iterable. This is less performant and used less often, which is why that was avoided. `clone` was instead provided as a nice alternative, should such a need arise.