# 200 Negate the Array of Numbers

Given an array of numbers, negate all elements contained within.

Negating a positive value - +n will return -n, because all + 's are removed.

Negating a negative value--n will return n, because the first - turns the second minus into a +.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/200%20Negate%20the%20Array%20of%20Numbers.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/200 Negate the Array of Numbers.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Given an array of numbers, negate all elements contained within.
//Negating a positive value - +n will return -n, because all + 's are removed.
//Negating a negative value--n will return n, because the first - turns the second minus into a +.
function negate(arr) {
    return arr.map(num => -num);
}
import { assertEquals } from '../testHelper.js';
assertEquals(negate([1, 2, 3, 4]), [-1, -2, -3, -4])
assertEquals(negate([-1, -2, -3, -4]), [1, 2, 3, 4])
assertEquals(negate([]), [])
~~~
