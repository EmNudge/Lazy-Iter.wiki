# What Are Lazy Iterables?

Lazy Iterables are a data structure that wraps around arrays which provides many performance benefits. To get more intricate detail and a tour of how to create your own lazy iterable class, check out [this article](https://dev.to/emnudge/lazy-iterators-from-scratch-2903).

As a brief summarization, the methods `.filter`, `.map`, and `.reduce` on arrays *must* loop over the entire array each time. They are much easier to reason about, but they don't allow for the `break` statement, as one might see in a for loop. These methods also create a new array each time.

These problems can be solved via a data-structure which delays the execution of these methods until specifically requested. At this point, methods can be executed on one element at a time. Execution can, therefore, be prematurely ended. This is with the introduction of the `.takeWhile` method. As the `LazyIter` class doesn't directly mutate the wrapped array, `LazyIter`s can be introduced randomly without worrying about mutations to the original data structure.

## Example

```js
const arr = [1, 2, 3, 4, 5];
const arrIter = new LazyIter(arr);

// cube values, remove even results, and then only return elements while the current element is under 30 
// takeWhile will skip iterations, unlike filter, making it more performant
arrIter
  .map(n => n ** 3)
  .filter(n => n % 2 == 1)
  .takeWhile(n => n < 30);
  
// collect is a consumer, which means it no longer returns the iterator
// collect runs through the array and applies all the functions in order
const newArr = arrIter.collect();
```

If you ever need to do any lower level mutations, the original array is stored in `arrIter.arr` and the functions object (that is increased whenever you call a non-consuming method) is stored in `arrIter.funcs`.

## What Is An Iterable?

You may be seeing that word a lot here. What is an iterable? Do you mean iterator?
Not exactly.

An iterable is anything which has a `[Symbol.iterator]` property which "implements the iterator protocol". This means that if we wanted to, we could iterate over that property. That we could shove it in a `for` loop and it would just work.

If something is an iterator or has a `[Symbol.iterator]` method that returns an iterator, it will work in instances where iterators are accepted. Arrays are a type that implements such a protocol. This means the following is valid code:
```js
const arr = [1, 2, 3];

console.log(...arr, 4);
// logs: 1 2 3 4

console.log([...arr, 4]);
// logs: [1, 2, 3, 4]

console.log([...arr[Symbol.iterator](), 4]);
// logs: [1, 2, 3, 4]

for (const num of arr) {
  console.log(num);
}
// logs:
// 1
// 2
// 3
```

`LazyIter` has such a method that implements the iterator protocol. This means that we can use it in the same way we used an array in the previous code example.

```js
const arr = [1, 2, 3];
const arrIter = new LazyIter(arr).map(n => n ** 2);

console.log([...arrIter]);
// logs: 1 4 9

for (const item of arrIter) {
  console.log(item)
}
// logs:
// 1
// 2
// 3
```

As an iterable, its next value is only computed once it's requested. This means that if we have some `.map` that performs complex calculations and a `LazyIter` instance that wraps an array of 1000 elements, we're not doing all those calculations at once. We're taking our time.

We can also prematurely exit from the `for` loop, completely skipping those calculations.

```js
const arr = [1, 2, 3, 4, 5, 6, 7, 8, 9];
const arrIter = new LazyIter(arr).map(complexCalculation);

// only perform complexCalculation once instead of 9 times since we break immediately
for (const item of arrIter) break;
```

As you may be able to see, it has multiple performance benefits by virtue of being an iterator and lazy. A lazy iterator.