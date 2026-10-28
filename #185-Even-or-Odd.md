# 185 Even or Odd

Given an array of integers, determine whether the sum of its elements is even or odd.

The return value should be a string("odd" or "even").

If the input array is empty, consider it as an array with a zero([0]).

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/185%20Even%20or%20Odd.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/185 Even or Odd.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Given an array of integers, determine whether the sum of its elements is even or odd.
//The return value should be a string("odd" or "even").
//If the input array is empty, consider it as an array with a zero([0]).
function evenOrOdd(arr) {
    return arr.reduce((acc, curr) => acc + curr, 0) % 2 === 0 ? 'even' : 'odd'
}
import { assertEquals } from '../testHelper.js';
assertEquals(evenOrOdd([0]), 'even')
assertEquals(evenOrOdd([1]), 'odd')
assertEquals(evenOrOdd([]), 'even')
assertEquals(evenOrOdd([0, 1, 5]), 'even')
assertEquals(evenOrOdd([0, 1, 3]), 'even')
assertEquals(evenOrOdd([1023, 1, 2]), 'even')
assertEquals(evenOrOdd([0, -1, -5]), 'even')
assertEquals(evenOrOdd([0, -1, -3]), 'even')
assertEquals(evenOrOdd([-1023, 1, -2]), 'even')
assertEquals(evenOrOdd([0, 1, 2]), 'odd')
assertEquals(evenOrOdd([0, 1, 4]), 'odd')
assertEquals(evenOrOdd([1023, 1, 3]), 'odd')
assertEquals(evenOrOdd([0, -1, 2]), 'odd')
assertEquals(evenOrOdd([0, 1, -4]), 'odd')
assertEquals(evenOrOdd([-1023, -1, 3]), 'odd')
~~~
