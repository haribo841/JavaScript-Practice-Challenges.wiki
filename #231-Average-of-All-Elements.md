# 231 Average of All Elements

Create a function that takes an array as an argument and returns true or false depending on whether the average of all elements in the array is a whole number or not.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/231%20Average%20of%20All%20Elements.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/231 Average of All Elements.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes an array as an argument and returns true or false depending on whether the average of all elements in the array is a whole number or not.
function isAvgWhole(arr) {
    return arr.reduce((acc, val) => acc + val, 0) % arr.length === 0;
}
import { assertEquals } from '../testHelper.js';
assertEquals(isAvgWhole([3, 5, 9]), false);
assertEquals(isAvgWhole([1, 1, 1, 1]), true);
assertEquals(isAvgWhole([1, 2, 3, 4, 5]), true);
assertEquals(isAvgWhole([5, 2, 4]), false);
assertEquals(isAvgWhole([11, 22]), false);
assertEquals(isAvgWhole([4, 1, 7, 9, 2, 5, 7, 2, 4]), false);
~~~
