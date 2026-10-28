# 073 Largest Number in an Array

Create a function that takes an array of numbers. Return the largest number in the array.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/073%20Largest%20Number%20in%20an%20Array.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/073 Largest Number in an Array.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes an array of numbers. Return the largest number in the array.
function findLargestNum(arr) {
    return arr.reduce((a, b) => Math.max(a, b));
}
import { assertEquals } from '../testHelper.js';
assertEquals(findLargestNum([4, 5, 1, 3]), 5)
assertEquals(findLargestNum([13, 27, 18, 26]), 27)
assertEquals(findLargestNum([32, 35, 37, 39]), 39)
assertEquals(findLargestNum([1000, 1001, 857, 1]), 1001)
assertEquals(findLargestNum([27364, 837363, 736736, 73635]), 837363)
assertEquals(findLargestNum([30, 2, 40, 3]), 40)
assertEquals(findLargestNum([0, 1, 0, 0, 1]), 1)
~~~
