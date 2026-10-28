# 191 Invert an Array

Create a function that takes an array of numbers arr and returns an inverted array.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/191%20Invert%20an%20Array.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/191 Invert an Array.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes an array of numbers arr and returns an inverted array.
function invertArray(arr) {
    return arr.map((x) => x === 0 ? 0 : -x);
}
import { assertEquals } from '../testHelper.js';
assertEquals(invertArray([1, 2, 3, 4, 5]), [-1, -2, -3, -4, -5])
assertEquals(invertArray([1, -2, 3, -4, 5]), [-1, 2, -3, 4, -5])
assertEquals(invertArray([]), [])
assertEquals(invertArray([0]), [0])
~~~
