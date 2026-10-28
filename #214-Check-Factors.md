# 214 Check Factors

Write a function that returns true if all integers in an array are factors of a number, and false otherwise.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/214%20Check%20Factors.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/214 Check Factors.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Write a function that returns true if all integers in an array are factors of a number, and false otherwise.
function checkFactors(factors, num) {
    return factors.every(factor => num % factor === 0);
}
import { assertEquals } from '../testHelper.js';
assertEquals(checkFactors([2, 3, 4], 12), true)
assertEquals(checkFactors([1, 2, 3, 8], 12), false, '8 is not a factor of 12')
assertEquals(checkFactors([1, 2, 50], 100), true)
assertEquals(checkFactors([1, 9, 81], 81), true)
assertEquals(checkFactors([5, 10, 50], 500), true)
assertEquals(checkFactors([5, 10, 499], 500), false, '499 is not a factor of 500')
assertEquals(checkFactors([3, 6], 9), false, '6 is not a factor of 9')
~~~
