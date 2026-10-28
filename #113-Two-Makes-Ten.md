# 113 Two Makes Ten

Create a function that takes two arguments.

Both arguments are integers, a and b.

Return true if one of them is 10 or if their sum is 10.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/113%20Two%20Makes%20Ten.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/113 Two Makes Ten.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes two arguments.
//Both arguments are integers, a and b.
//Return true if one of them is 10 or if their sum is 10.
function makesTen(a, b) {
    return a === 10 || b === 10 || a + b === 10;
}
import { assertEquals } from '../testHelper.js';
assertEquals(makesTen(9, 10), true)
assertEquals(makesTen(9, 9), false)
assertEquals(makesTen(1, 9), true)
assertEquals(makesTen(10, 1), true)
assertEquals(makesTen(10, 10), true)
assertEquals(makesTen(8, 2), true)
assertEquals(makesTen(8, 3), false)
assertEquals(makesTen(10, 42), true)
assertEquals(makesTen(12, -2), true)
~~~
