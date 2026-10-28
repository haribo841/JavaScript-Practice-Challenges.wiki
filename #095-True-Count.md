# 095 True Count

Create a function which returns the number of true values there are in an array.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/095%20True%20Count.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/095 True Count.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function which returns the number of true values there are in an array.
function countTrue(arr) {
    return arr.filter(Boolean).length;
}
import { assertEquals } from '../testHelper.js';
assertEquals(countTrue([true, false, false, true, false]), 2)
assertEquals(countTrue([false, false, false, false]), 0)
assertEquals(countTrue([]), 0)
assertEquals(countTrue([false, false, true, true, false, false, false, true, true, true, true, false, true, true, false]), 8)
assertEquals(countTrue([true, false, true, true, false, false, false, false, false]), 3)
assertEquals(countTrue([false, true, true, false, true, true, false, true, false, true, false, true, false, true, false]), 8)
assertEquals(countTrue([true, false, true, true, true, false, true, true, false, false]), 6)
assertEquals(countTrue([false, false, false, false, true, false, true, false, true, false, false]), 3)
assertEquals(countTrue([true, false, false, false, true, false, false, true, false, false, false]), 3)
assertEquals(countTrue([true, true, false, true, false, false, false, false, true, false]), 4)
assertEquals(countTrue([true, false, true, true, false, true, true, true, true, false, true, false, true, false]), 9)
assertEquals(countTrue([true, false, true, true, true, true, false, true, true, false, true, false, false, false, false]), 8)
assertEquals(countTrue([true, true, false, false, false, false, true, false, true, true, false, true]), 6)
~~~
