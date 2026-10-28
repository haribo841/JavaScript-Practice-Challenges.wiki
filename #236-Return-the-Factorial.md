# 236 Return the Factorial

Create a function that takes an integer and returns the factorial of that integer.

That is, the integer multiplied by all positive lower integers.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/236%20Return%20the%20Factorial.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/236 Return the Factorial.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes an integer and returns the factorial of that integer.
//That is, the integer multiplied by all positive lower integers.
function factorial(int) {
    return int === 0 ? 1 : int * factorial(int - 1);
}
import { assertEquals } from '../testHelper.js';
assertEquals(factorial(2), 2)
assertEquals(factorial(6), 720)
assertEquals(factorial(3), 6)
assertEquals(factorial(12), 479001600)
assertEquals(factorial(5), 120)
~~~
