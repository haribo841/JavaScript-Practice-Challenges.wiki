# 248 Truthy or Falsy

Create a function that takes an argument of any data type and returns 1 if it's truthy and 0 if it's falsy.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/248%20Truthy%20or%20Falsy.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/248 Truthy or Falsy.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes an argument of any data type and returns 1 if it's truthy and 0 if it's falsy.
function isTruthy(input) {
    return input ? 1 : 0;
}
import { assertEquals } from '../testHelper.js';
assertEquals(isTruthy(1), 1)
assertEquals(isTruthy(-1), 1)
assertEquals(isTruthy("false"), 1)
assertEquals(isTruthy([]), 1)
assertEquals(isTruthy(true), 1)
assertEquals(isTruthy({}), 1)
assertEquals(isTruthy(function () { }), 1)
assertEquals(isTruthy(0), 0)
assertEquals(isTruthy(""), 0)
assertEquals(isTruthy(null), 0)
assertEquals(isTruthy(undefined), 0)
assertEquals(isTruthy(false), 0)
assertEquals(isTruthy(Number.NaN), 0)
assertEquals(isTruthy(''), 0)
~~~
