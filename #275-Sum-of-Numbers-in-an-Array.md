# 275 Sum of Numbers in an Array

Create a function that takes an array of numbers nums as an argument.

Square each number in the array if the number is even and square root √ the number if it is odd.

Return the sum of the new array rounded to two decimal places.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/275%20Sum%20of%20Numbers%20in%20an%20Array.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/275 Sum of Numbers in an Array.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes an array of numbers nums as an argument.
//Square each number in the array if the number is even and square root √ the number if it is odd.
//Return the sum of the new array rounded to two decimal places.
function arraySum(nums) {
    return Math.round(nums.reduce((acc, num) => acc + (num % 2 === 0 ? num ** 2 : Math.sqrt(num)), 0) * 100) / 100;
}
import { assertEquals } from '../testHelper.js';
assertEquals(arraySum([1, 3, 3, 1, 10]), 105.46)
assertEquals(arraySum([0, 3, 3, 1, 10]), 104.46)
assertEquals(arraySum([1, 31, 3, 11, 0]), 11.62)
assertEquals(arraySum([1, 2, 3, 4, 5, 6, 8]), 124.97)
assertEquals(arraySum([2, 3, 4, 5]), 23.97)
assertEquals(arraySum([2, 4, 6, 8, 9, 11]), 126.32)
assertEquals(arraySum([6, 5, 7, 2, 1]), 45.88)
assertEquals(arraySum([2, 2, 2, 2]), 16)
assertEquals(arraySum([5, 1, 2, 3, 4, 6, 7, 8, 4]), 143.61)
assertEquals(arraySum([2, 4, 3, 2, 3, 4, 4, 5]), 61.7)
assertEquals(arraySum([1, 14, 9, 8, 17, 21]), 272.71)
assertEquals(arraySum([7, 23, 22, 6, 8, 2]), 595.44)
assertEquals(arraySum([33, 2, 1, 5, 0, 5]), 15.22)
assertEquals(arraySum([5, 6, 7, 3, 22, 2]), 530.61)
assertEquals(arraySum([3, 4, 5, 6, 7, 8]), 122.61)
assertEquals(arraySum([1, 4, 5, 6, 7, 2, 3]), 63.61)
assertEquals(arraySum([2, 7, 0, 3, 4, 8, 3]), 90.11)
assertEquals(arraySum([9, 3, 0, 2, 7, 8]), 75.38)
assertEquals(arraySum([7, 7, 7, 7, 1]), 11.58)
assertEquals(arraySum([6, 7, 8, 9, 10, 3, 4]), 223.38)
assertEquals(arraySum([4, 5, 7, 8, 1, 2, 3, 0]), 91.61)
assertEquals(arraySum([9, 8, 7, 6, 5, 4, 3, 2]), 129.61)
~~~
