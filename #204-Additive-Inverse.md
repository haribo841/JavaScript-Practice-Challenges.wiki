# 204 Additive Inverse

A number added with its additive inverse equals zero. Create a function that returns an array of additive inverses.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/204%20Additive%20Inverse.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/204 Additive Inverse.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//A number added with its additive inverse equals zero. Create a function that returns an array of additive inverses.
function additiveInverse(arr) {
    return arr.map(x => -x);
}
import { assertEquals } from '../testHelper.js';
assertEquals(additiveInverse([5, -7, 8, 3]), [-5, 7, -8, -3])
assertEquals(additiveInverse([1, 1, 1, 1, 1]), [-1, -1, -1, -1, -1])
assertEquals(additiveInverse([-5, -25, 35]), [5, 25, -35])
~~~
