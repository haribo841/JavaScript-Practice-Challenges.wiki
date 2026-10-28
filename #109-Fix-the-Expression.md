# 109 Fix the Expression

Fix the code so the function returns true if and only if x is equal to 7.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/109%20Fix%20the%20Expression.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/109 Fix the Expression.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Fix the code so the function returns true if and only if x is equal to 7.
function isSeven(x) {
	return x === 7;
}
import { assertEquals } from '../testHelper.js';
assertEquals(isSeven(4), false)
assertEquals(isSeven(9), false)
assertEquals(isSeven(7), true)
assertEquals(isSeven(10), false)
assertEquals(isSeven(20), false)
assertEquals(isSeven(7), true)
~~~
