# 107 Hurdle Jump

Create a function that takes an array of hurdle heights and a jumper's jump height, and determine whether or not the hurdler can clear all the hurdles.

A hurdler can clear a hurdle if their jump height is greater than or equal to the hurdle height.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/107%20Hurdle%20Jump.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/107 Hurdle Jump.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes an array of hurdle heights and a jumper's jump height, and determine whether or not the hurdler can clear all the hurdles.
//A hurdler can clear a hurdle if their jump height is greater than or equal to the hurdle height.
function hurdleJump(hurdles, jumpHeight) {
    return Math.max(...hurdles) <= jumpHeight;
}
import { assertEquals } from '../testHelper.js';
assertEquals(hurdleJump([1, 2, 3, 4, 5], 5), true)
assertEquals(hurdleJump([5, 5, 3, 4, 5], 3), false)
assertEquals(hurdleJump([5, 4, 5, 6], 10), true)
assertEquals(hurdleJump([1, 2, 1], 1), false)
assertEquals(hurdleJump([3, 3, 3], 4), true)
assertEquals(hurdleJump([4, 4], 3), false)
assertEquals(hurdleJump([], 4), true)
~~~
