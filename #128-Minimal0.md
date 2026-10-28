# 128 Minimal0

Write a function that returns true if the given integer is even, and false if it's odd.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/128%20Minimal0.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/128 Minimal0.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Write a function that returns true if the given integer is even, and false if it's odd.
function isEven(n) {
    return n % 2 === 0;
}
import { assertEquals } from '../testHelper.js';
assertEquals(isEven(2), true)
assertEquals(isEven(3), false)
assertEquals(isEven(10), true)
assertEquals(isEven(31), false)
assertEquals(isEven(666), true)
assertEquals(isEven(777), false)
assertEquals(isEven(3482034), true)
assertEquals(isEven(3482035), false)
~~~
