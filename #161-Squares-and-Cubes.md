# 161 Squares and Cubes

Create a function that takes an array of two numbers and checks if the square root of the first number is equal to the cube root of the second number.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/161%20Squares%20and%20Cubes.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/161 Squares and Cubes.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes an array of two numbers and checks if the square root of the first number is equal to the cube root of the second number.
function checkSquareAndCube(arr) {
    return Math.sqrt(arr[0]) === Math.cbrt(arr[1]);
}
import { assertEquals } from '../testHelper.js';
assertEquals(checkSquareAndCube([4, 8]), true)
assertEquals(checkSquareAndCube([5, 12]), false)
assertEquals(checkSquareAndCube([9, 27]), true)
assertEquals(checkSquareAndCube([25, 120]), false)
assertEquals(checkSquareAndCube([25, 125]), true)
assertEquals(checkSquareAndCube([36, 215]), false)
assertEquals(checkSquareAndCube([36, 217]), false)
assertEquals(checkSquareAndCube([144, 1728]), true)
assertEquals(checkSquareAndCube([1, 1]), true)
assertEquals(checkSquareAndCube([676, 17576]), true)
~~~
