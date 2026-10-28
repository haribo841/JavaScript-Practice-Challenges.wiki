# 235 Even All the Way

Given an array of numbers, return an array which contains all the even numbers in the original array, which also have even indices.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/235%20Even%20All%20the%20Way.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/235 Even All the Way.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Given an array of numbers, return an array which contains all the even numbers in the original array, which also have even indices.
function getOnlyEvens(nums) {
    return nums.filter((num, index) => num % 2 === 0 && index % 2 === 0);
}
import { assertEquals } from '../testHelper.js';
assertEquals(getOnlyEvens([1, 3, 2, 6, 4, 8]), [2, 4])
assertEquals(getOnlyEvens([0, 1, 2, 3, 4]), [0, 2, 4])
assertEquals(getOnlyEvens([1, 2, 3, 4, 5]), [])
assertEquals(getOnlyEvens([37, 26, 18, 42, 2, 30]), [18, 2])
assertEquals(getOnlyEvens([49, 41, 30, 44, 26, 0, 5]), [30, 26])
assertEquals(getOnlyEvens([47, 47, 12, 3, 48]), [12, 48])
assertEquals(getOnlyEvens([30, 26, 0, 13, 20, 38, 50, 2]), [30, 0, 20, 50])
assertEquals(getOnlyEvens([34, 21, 38, 28, 13, 8, 26, 29, 24, 5]), [34, 38, 26, 24])
assertEquals(getOnlyEvens([47, 31, 24, 37, 29, 41, 31, 49, 4, 24]), [24, 4])
assertEquals(getOnlyEvens([45, 47, 20, 49]), [20])
assertEquals(getOnlyEvens([20, 14, 10, 32, 28, 6, 49, 5, 46]), [20, 10, 28, 46])
assertEquals(getOnlyEvens([39, 45, 5]), [])
assertEquals(getOnlyEvens([45, 3, 50, 15, 49]), [50])
assertEquals(getOnlyEvens([45, 25, 10, 47, 24, 30, 28, 48]), [10, 24, 28])
assertEquals(getOnlyEvens([10, 16, 9, 40, 28, 21, 37, 4, 45]), [10, 28])
assertEquals(getOnlyEvens([31, 25, 19, 49, 50, 22]), [50])
assertEquals(getOnlyEvens([38, 36, 8, 34, 8, 45, 4, 45, 2, 9]), [38, 8, 8, 4, 2])
assertEquals(getOnlyEvens([38, 21, 50, 14]), [38, 50])
assertEquals(getOnlyEvens([24, 16, 32, 14, 32, 42, 13, 33, 13, 39]), [24, 32, 32])
assertEquals(getOnlyEvens([38, 24, 4, 49, 5, 33, 1, 10, 3]), [38, 4])
assertEquals(getOnlyEvens([46]), [46])
assertEquals(getOnlyEvens([13, 6, 12, 23, 31, 14, 2]), [12, 2])
assertEquals(getOnlyEvens([7, 1, 34, 14, 26, 3, 7, 7]), [34, 26])
assertEquals(getOnlyEvens([31, 11, 26, 19, 45, 12]), [26])
assertEquals(getOnlyEvens([22]), [22])
assertEquals(getOnlyEvens([29, 11]), [])
assertEquals(getOnlyEvens([6, 6, 37, 10, 4]), [6, 4])
assertEquals(getOnlyEvens([6, 46, 12, 47, 49, 26, 40, 28, 38]), [6, 12, 40, 38])
assertEquals(getOnlyEvens([31]), [])
assertEquals(getOnlyEvens([28, 44, 4, 31, 30, 46, 37]), [28, 4, 30])
assertEquals(getOnlyEvens([24]), [24])
assertEquals(getOnlyEvens([23, 41, 49, 5, 0, 46, 15, 15]), [0])
assertEquals(getOnlyEvens([44, 39, 15]), [44])
~~~
