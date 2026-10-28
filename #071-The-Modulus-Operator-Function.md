# 071 The Modulus Operator Function

Create a function that will work as the modulus operator % without using the modulus operator.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/071%20The%20Modulus%20Operator%20Function.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/071 The Modulus Operator Function.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that will work as the modulus operator % without using the modulus operator.
function mod(a, b) {
    return a - Math.floor(a / b) * b;
}
import { assertEquals } from '../testHelper.js';
assertEquals(mod(0, 3), 0)
assertEquals(mod(1, 3), 1)
assertEquals(mod(5, 3), 2)
assertEquals(mod(4, 5), 4)
assertEquals(mod(218, 5), 3)
~~~
