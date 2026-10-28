# 133 To the Power of

Create a function that takes a base number and an exponent number and returns the calculation.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/133%20To%20the%20Power%20of.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/133 To the Power of.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes a base number and an exponent number and returns the calculation.
function calculateExponent(num, exp) {
    return num ** exp;
}
import { assertEquals } from '../testHelper.js';
assertEquals(calculateExponent(5, 5), 3125)
assertEquals(calculateExponent(3, 3), 27)
assertEquals(calculateExponent(10, 10), 10000000000)
~~~
