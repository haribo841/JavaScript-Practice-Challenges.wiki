# 138 Array Indexing

Given an index and an array, return the value of the array with the given index.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/138%20Array%20Indexing.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/138 Array Indexing.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Given an index and an array, return the value of the array with the given index.
function valueAt(arr, i) {
    return arr[Math.floor(i)];
}
import { assertEquals } from '../testHelper.js';
assertEquals(valueAt([1, 2, 3, 4, 5, 6], 10 / 2), 6)
assertEquals(valueAt([1, 2, 3, 4], 6.535355314 / 2), 4)
assertEquals(valueAt([1, 2], 1.0 / 2), 1)
assertEquals(valueAt([1, 2, 3, 4, 5, 6], 8.0 / 2), 5)
~~~
