# 143 Less Than, Greater Than

Create a function that takes two numbers num1, num2, and an array arr and returns an array containing all the numbers in arr greater than num1 and less than num2.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/143%20Less%20Than%2C%20Greater%20Than.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/143 Less Than, Greater Than.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes two numbers num1, num2, and an array arr and returns an array containing all the numbers in arr greater than num1 and less than num2.
function arrBetween(num1, num2, arr) {
    return arr.filter(x => x > num1 && x < num2);
}
import { assertEquals } from '../testHelper.js';
assertEquals(arrBetween(7, 32, [1, 2, 3, 78]), [])
assertEquals(arrBetween(0, 9, [1, 2, 3, 78]), [1, 2, 3])
assertEquals(arrBetween(-5, 3, [-8, 0, 0, 20, -3]), [0, 0, -3])
assertEquals(arrBetween(1, 1, [1, 0, 3, 7]), [])
assertEquals(arrBetween(0, 310, [1, -2, 300, 78765, 100, 99, 98, 234]), [1, 300, 100, 99, 98, 234])
~~~
