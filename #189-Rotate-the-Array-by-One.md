# 189 Rotate the Array by One

Given an array, rotate the values clockwise by one (the last value is sent to the first position).

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/189%20Rotate%20the%20Array%20by%20One.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/189 Rotate the Array by One.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Given an array, rotate the values clockwise by one (the last value is sent to the first position).
function rotateByOne(arr) {
    return [arr[arr.length - 1], ...arr.slice(0, -1)]
}
import { assertEquals } from '../testHelper.js';
assertEquals(rotateByOne([1, 2, 3, 4, 5]), [5, 1, 2, 3, 4])
assertEquals(rotateByOne([6, 5, 8, 9, 7]), [7, 6, 5, 8, 9])
assertEquals(rotateByOne([20, 15, 26, 8, 4]), [4, 20, 15, 26, 8])
assertEquals(rotateByOne([7, 8, 6, 4, 5]), [5, 7, 8, 6, 4])
assertEquals(rotateByOne([5, 9, 45, 1, 2]), [2, 5, 9, 45, 1])
assertEquals(rotateByOne([5, 9, 45, 1, 2, 8, 10, 12, 15]), [15, 5, 9, 45, 1, 2, 8, 10, 12])
~~~
