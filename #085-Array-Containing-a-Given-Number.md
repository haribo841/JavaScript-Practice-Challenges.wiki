# 085 Array Containing a Given Number

Write a function to check if an array contains a particular number.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/085%20Array%20Containing%20a%20Given%20Number.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/085 Array Containing a Given Number.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Write a function to check if an array contains a particular number.
function check(arr, el) {
    return arr.includes(el);
}
import { assertEquals } from '../testHelper.js';
assertEquals(check([1, 2, 3, 4, 5], 3), true)
assertEquals(check([1, 1, 2, 1, 1], 3), false)
assertEquals(check([1, 1, 2, 1, 5, 4, 7], 7), true)
assertEquals(check([1, 1, 2, 1, 5, 4, 7], 8), false)
assertEquals(check([5, 5, 5, 6], 5), true)
assertEquals(check([], 5), false)
~~~
