# 087 Reverse an Array

Write a function to reverse an array.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/087%20Reverse%20an%20Array.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/087 Reverse an Array.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Write a function to reverse an array.
function reverse(arr) {
    return arr.slice().reverse();
}
import { assertEquals } from '../testHelper.js';
assertEquals(reverse([1, 2, 3, 4]), [4, 3, 2, 1])
assertEquals(reverse([5, 6, 7]), [7, 6, 5])
assertEquals(reverse([9, 9, 2, 3, 4]), [4, 3, 2, 9, 9])
assertEquals(reverse([3, 3]), [3, 3])
assertEquals(reverse([-1, -1, -1]), [-1, -1, -1])
assertEquals(reverse([]), [])
~~~
