# 169 Multiply Every Array Item by Two

Create a function that takes an array with numbers and return an array with the elements multiplied by two.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/169%20Multiply%20Every%20Array%20Item%20by%20Two.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/169 Multiply Every Array Item by Two.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes an array with numbers and return an array with the elements multiplied by two.
function getMultipliedArr(arr) {
    return arr.map(x => x * 2);
}
import { assertEquals } from '../testHelper.js';
assertEquals(getMultipliedArr([2, 5, 3]), [4, 10, 6])
assertEquals(getMultipliedArr([1, 86, -5]), [2, 172, -10])
assertEquals(getMultipliedArr([5, 382, 0]), [10, 764, 0])
~~~
