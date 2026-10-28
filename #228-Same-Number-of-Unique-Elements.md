# 228 Same Number of Unique Elements

Write a function that returns true if two arrays have the same number of unique elements, and false otherwise.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/228%20Same%20Number%20of%20Unique%20Elements.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/228 Same Number of Unique Elements.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Write a function that returns true if two arrays have the same number of unique elements, and false otherwise.
function same(a1, a2) {
    return new Set(a1).size === new Set(a2).size;
}
import { assertEquals } from '../testHelper.js';
assertEquals(same([1, 3, 4, 4, 4], [2, 5, 7]), true)
assertEquals(same([9, 8, 7, 6], [4, 4, 3, 1]), false)
assertEquals(same([2], [3, 3, 3, 3, 3]), true)
assertEquals(same([5, 6, 7, 9], [4, 1]), false)
assertEquals(same([5, 9, 9], [9, 5]), true)
assertEquals(same([1, 1, 1, 4], [1, 4, 4, 4, 4, 4]), true)
assertEquals(same([], []), true)
~~~
