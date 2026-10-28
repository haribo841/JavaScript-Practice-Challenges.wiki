# 263 Check if Number is within a Given Range

Given a number and an object with min and max properties, return true if the number lies within the given range (inclusive).

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/263%20Check%20if%20Number%20is%20within%20a%20Given%20Range.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/263 Check if Number is within a Given Range.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Given a number and an object with min and max properties, return true if the number lies within the given range (inclusive).
function isInRange(num, range) {
        return num >= range.min && num <= range.max;
}
import { assertEquals } from '../testHelper.js';
assertEquals(isInRange(4, { min: 0, max: 5 }), true)
assertEquals(isInRange(4, { min: 4, max: 5 }), true)
assertEquals(isInRange(4, { min: 0, max: 4 }), true)
assertEquals(isInRange(4, { min: 6, max: 10 }), false)
assertEquals(isInRange(11, { min: 6, max: 10 }), false)
assertEquals(isInRange(5, { min: 5, max: 5 }), true)
assertEquals(isInRange(1.5, { min: 1.25, max: 1.75 }), true)
assertEquals(isInRange(1.1, { min: 1.25, max: 1.75 }), false)
assertEquals(isInRange(1.8, { min: 1.25, max: 1.75 }), false)
assertEquals(isInRange(-1, { min: -1, max: 1 }), true)
~~~
