# 091 Sum of Cubes

Create a function that takes in an array of numbers and returns the sum of its cubes.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/091%20Sum%20of%20Cubes.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/091 Sum of Cubes.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes in an array of numbers and returns the sum of its cubes.
function sumOfCubes(nums) {
    return nums.reduce((acc, num) => acc + Math.pow(num, 3), 0);
}
import { assertEquals } from '../testHelper.js';
assertEquals(sumOfCubes([1, 5, 9]), 855)
assertEquals(sumOfCubes([3, 4, 5]), 216)
assertEquals(sumOfCubes([1, 1, 1]), 3)
assertEquals(sumOfCubes([2]), 8)
assertEquals(sumOfCubes([5, 1, 2]), 134)
assertEquals(sumOfCubes([32]), 32768)
assertEquals(sumOfCubes([5, 9, 4, 4, 9]), 1711)
assertEquals(sumOfCubes([0, 1, 2]), 9)
assertEquals(sumOfCubes([]), 0)
~~~
