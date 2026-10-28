# 213 Minimum Removals to Make Sum Even

Create a function that returns the minimum number of removals to make the sum of all elements in an array even.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/213%20Minimum%20Removals%20to%20Make%20Sum%20Even.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/213 Minimum Removals to Make Sum Even.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that returns the minimum number of removals to make the sum of all elements in an array even.
function minimumRemovals(arr) {
    return arr.reduce((sum, num) => sum + num, 0) % 2 === 0 ? 0 : 1;
}
import { assertEquals } from '../testHelper.js';
assertEquals(minimumRemovals([1, 2, 3, 4, 5]), 1)
assertEquals(minimumRemovals([5, 7, 9, 11]), 0)
assertEquals(minimumRemovals([5, 7, 9, 12]), 1)
assertEquals(minimumRemovals([5, 8, 8, 8]), 1)
assertEquals(minimumRemovals([5, 8, 8, 8, 9, 9]), 1)
assertEquals(minimumRemovals([9, 8, 8, 8, 9, 9]), 1)
assertEquals(minimumRemovals([5, 5, 4, 4, 3, 3]), 0)
assertEquals(minimumRemovals([5, 3, 4, 4, 3]), 1)
assertEquals(minimumRemovals([5, 3, 4, 4, 0]), 0)
~~~
