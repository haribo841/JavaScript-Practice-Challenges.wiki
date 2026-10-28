# 207 Find the Smallest Number in an Array

Create a function that takes an array of numbers and returns the smallest number in the set.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/207%20Find%20the%20Smallest%20Number%20in%20an%20Array.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/207 Find the Smallest Number in an Array.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes an array of numbers and returns the smallest number in the set.
function findSmallestNum(arr) {
    return Math.min(...arr);
}
import { assertEquals } from '../testHelper.js';
assertEquals(findSmallestNum([34, 15, 88, 2]), 2)
assertEquals(findSmallestNum([34, -345, -1, 100]), -345)
assertEquals(findSmallestNum([-76, 1.345, 1, 0]), -76)
assertEquals(findSmallestNum([0.4356, 0.8795, 0.5435, -0.9999]), -0.9999)
assertEquals(findSmallestNum([7, 7, 7]), 7)
assertEquals(findSmallestNum([4, 6, 1, 3, 4, 5, 5, 1]), 1)
assertEquals(findSmallestNum([-4, -6, -8, -1]), -8)
assertEquals(findSmallestNum([54, 76, 23, 54]), 23)
assertEquals(findSmallestNum([100]), 100)
assertEquals(findSmallestNum([0, 1, 2, 3, 4, 5]), 0)
~~~
