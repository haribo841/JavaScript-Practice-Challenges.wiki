# 190 Get the Sum of All Array Elements

Create a function that takes an array and returns the sum of all numbers in the array.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/190%20Get%20the%20Sum%20of%20All%20Array%20Elements.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/190 Get the Sum of All Array Elements.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes an array and returns the sum of all numbers in the array.
function getSumOfItems(arr) {
    return arr.reduce((acc, curr) => acc + curr, 0)
}
import { assertEquals } from '../testHelper.js';
assertEquals(getSumOfItems([2, 7, 4]), 13)
assertEquals(getSumOfItems([45, 3, 0]), 48)
assertEquals(getSumOfItems([-2, 84, 23]), 105)
~~~
