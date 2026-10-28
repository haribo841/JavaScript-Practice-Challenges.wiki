# 224 Checking Even Numbers

Create a function that takes in an array and returns true if all its values are even, and false otherwise.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/224%20Checking%20Even%20Numbers.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/224 Checking Even Numbers.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes in an array and returns true if all its values are even, and false otherwise.
function checkAllEven(arr) {
    return arr.every(x => x % 2 === 0);
}
import { assertEquals } from '../testHelper.js';
assertEquals(checkAllEven([1, 2, 3, 4]), false)
assertEquals(checkAllEven([2, 4, 6]), true)
assertEquals(checkAllEven([5, 6, 8, 10]), false)
assertEquals(checkAllEven([-2, 2, -2, 2]), true)
~~~
