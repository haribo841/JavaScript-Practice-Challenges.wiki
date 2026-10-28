# 227 Even Number Generator

Create a function that finds all even numbers from 1 to the given number.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/227%20Even%20Number%20Generator.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/227 Even Number Generator.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that finds all even numbers from 1 to the given number.
function findEvenNums(num) {
    return Array.from({ length: Math.floor(num / 2) }, (_, i) => (i + 1) * 2);
}
import { assertEquals } from '../testHelper.js';
assertEquals(findEvenNums(4), [2, 4])
assertEquals(findEvenNums(8), [2, 4, 6, 8])
assertEquals(findEvenNums(2), [2])
assertEquals(findEvenNums(1), [])
assertEquals(findEvenNums(9), [2, 4, 6, 8])
assertEquals(findEvenNums(11), [2, 4, 6, 8, 10])
~~~
