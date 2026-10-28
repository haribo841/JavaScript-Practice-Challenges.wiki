# 010 Are the Numbers Equal

Create a function that returns true when num1 is equal to num2; otherwise return false.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/010%20Are%20the%20Numbers%20Equal.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/010 Are the Numbers Equal.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that returns true when num1 is equal to num2; otherwise return false.
function isSameNum(num1, num2) {
    return typeof num1 === 'number' && typeof num2 === 'number' && num1 === num2;
}
import { assertEquals } from '../testHelper.js';
assertEquals(isSameNum(4, 8), false)
assertEquals(isSameNum(2, 2), true)
assertEquals(isSameNum(0, 6), false)
assertEquals(isSameNum(2, "2"), false)

assertEquals(isSameNum(2, 2), true)
assertEquals(isSameNum("1", 5), false)
assertEquals(isSameNum(88, 88), true)
assertEquals(isSameNum(36, 35), false)
assertEquals(isSameNum("1", 1), false)
assertEquals(isSameNum(1, 1), true)
assertEquals(isSameNum(5, 6), false)
assertEquals(isSameNum("1", "1"), false)
~~~
