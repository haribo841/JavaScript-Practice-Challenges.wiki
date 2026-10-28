# 077 Difference of Max and Min Numbers in Array

Create a function that takes an array and returns the difference between the biggest and smallest numbers.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/077%20Difference%20of%20Max%20and%20Min%20Numbers%20in%20Array.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/077 Difference of Max and Min Numbers in Array.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes an array and returns the difference between the biggest and smallest numbers.
function diffMaxMin(arr) {
    return Math.max(...arr) - Math.min(...arr);
}
import { assertEquals } from '../testHelper.js';
assertEquals(diffMaxMin([10, 4, 1, 2, 8, 91]), 90)
assertEquals(diffMaxMin([-70, 43, 34, 54, 22]), 124)
~~~
