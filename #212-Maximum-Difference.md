# 212 Maximum Difference

Given an array of integers, return the difference between the largest and smallest integers in the array.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/212%20Maximum%20Difference.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/212 Maximum Difference.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Given an array of integers, return the difference between the largest and smallest integers in the array.
function difference(nums) {
    return Math.max(...nums) - Math.min(...nums);
}
import { assertEquals } from '../testHelper.js';
assertEquals(difference([-9, -8, 6, -9, 15, 6]), 24)
assertEquals(difference([-5, 6, 18, 4, 16, -2]), 23)
assertEquals(difference([-2, 20, -9, -9, -2, -7]), 29)
assertEquals(difference([4, -2, 11, -9, 15, 2]), 24)
assertEquals(difference([15, 10, 3, -6, 6, 19]), 25)
assertEquals(difference([1, 7, 18, -1, -2, 9]), 20)
assertEquals(difference([5, 1, -9, 7, -8, -10]), 17)
assertEquals(difference([-4, 17, -4, 20, -7, 0]), 27)
assertEquals(difference([-2, 11, 11, -3, -3, -3]), 14)
assertEquals(difference([1, 15, 14, 20, 10, 6]), 19)
assertEquals(difference([4, 17, 12, 2, 10, 2]), 15)
assertEquals(difference([-3, 3, 20, 10, 0, 17]), 23)
assertEquals(difference([-3, 6, 20, 9, 6, 7]), 23)
assertEquals(difference([16, 15, 1, 18, -7, -3]), 25)
assertEquals(difference([-7, 4, -4, -3, -8, -9]), 13)
assertEquals(difference([15, 8, 17, 18, 10, 10]), 10)
assertEquals(difference([-3, 20, 16, 8, 18, -10]), 30)
assertEquals(difference([6, 18, 9, 1, 3, 1]), 17)
assertEquals(difference([20, 18, -2, -10, -10, 17]), 30)
assertEquals(difference([18, 20, -7, -4, -2, -8]), 28)
~~~
