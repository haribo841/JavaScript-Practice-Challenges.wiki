# 102 Find the Index2

Create a function that searches for the index of a given item in an array.

If the item is present, it should return the index, otherwise, it should return -1.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/102%20Find%20the%20Index2.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/102 Find the Index2.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that searches for the index of a given item in an array.
//If the item is present, it should return the index, otherwise, it should return -1.
function search(arr, item) {
    return arr.indexOf(item);
}
import { assertEquals } from '../testHelper.js';
assertEquals(search([1, 2, 3, 4], 3), 2)
assertEquals(search([2, 4, 6, 8, 10], 8), 3)
assertEquals(search([1, 3, 5, 7, 9], 11), -1)
assertEquals(search([1, 5, 7, 11, 25, 100, 200, 350], 5), 1)
~~~
