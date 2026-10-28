# 166 AND, OR and NOT

You will need to write three unfinished logic gates.

Continue to write the three logic gates: AND, OR, and NOT.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/166%20AND%2C%20OR%20and%20NOT.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/166 AND, OR and NOT.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//You will need to write three unfinished logic gates.
//Continue to write the three logic gates: AND, OR, and NOT.
function NOT(n) {
    return n === 0 ? 1 : 0;
}

function AND(a, b) {
    return a === 1 && b === 1 ? 1 : 0;
}

function OR(a, b) {
    return a === 1 || b === 1 ? 1 : 0;
}
import { assertEquals } from '../testHelper.js';
assertEquals(AND(1, 1), 1)
assertEquals(OR(1, 1), 1)
assertEquals(AND(0, 1), 0)
assertEquals(AND(0, 0), 0)
assertEquals(OR(0, 1), 1)
assertEquals(OR(1, 0), 1)
assertEquals(OR(0, 0), 0)
assertEquals(NOT(0), 1)
assertEquals(AND(1, 0), 0)
assertEquals(NOT(1), 0)
~~~
