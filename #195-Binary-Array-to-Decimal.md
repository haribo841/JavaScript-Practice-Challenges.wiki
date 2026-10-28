# 195 Binary Array to Decimal

In mathematics and digital electronics, a binary number is a number expressed in the base-2 numeral system or binary numeral system.

Given an array of ones and zeroes of a binary number, return the equivalent decimal value.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/195%20Binary%20Array%20to%20Decimal.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/195 Binary Array to Decimal.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//In mathematics and digital electronics, a binary number is a number expressed in the base-2 numeral system or binary numeral system.
//Given an array of ones and zeroes of a binary number, return the equivalent decimal value.
function binaryToDecimal(arr) {
    return arr.reduce((acc, val, index) => acc + val * Math.pow(2, arr.length - 1 - index), 0);
}
import { assertEquals } from '../testHelper.js';
assertEquals(binaryToDecimal([0, 0, 0, 1]), 1)
assertEquals(binaryToDecimal([0, 0, 1, 0]), 2)
assertEquals(binaryToDecimal([1, 1, 1, 1]), 15)
assertEquals(binaryToDecimal([0, 1, 1, 0]), 6)
assertEquals(binaryToDecimal([1, 0, 1, 0, 1, 1, 1]), 87)
assertEquals(binaryToDecimal([1, 1, 1, 1, 1, 0, 1, 1, 0, 1]), 1005)
assertEquals(binaryToDecimal([1, 1, 1, 1, 1, 0, 1, 1, 1, 0, 1]), 2013)
~~~
