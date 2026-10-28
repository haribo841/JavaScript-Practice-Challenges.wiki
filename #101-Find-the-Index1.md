# 101 Find the Index1

Create a function that finds the index of a given item.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/101%20Find%20the%20Index1.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/101 Find the Index1.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that finds the index of a given item.
function search(arr, item) {
    return arr.indexOf(item);
}
import { assertEquals } from '../testHelper.js';
assertEquals(search([1, 5, 3], 5), 1)
assertEquals(search([9, 8, 3], 3), 2)
assertEquals(search([1, 2, 3], 4), -1)
assertEquals(search([1, 5, 3, 10, 17, 20, -6], 20), 5)
~~~
