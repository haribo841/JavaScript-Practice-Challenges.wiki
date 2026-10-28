# 271 Narcissistic Number

Create a function that returns true or false depending upon whether the given number n is a Narcissistic number or not.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/271%20Narcissistic%20Number.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/271 Narcissistic Number.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that returns true or false depending upon whether the given number n is a Narcissistic number or not.
function isNarcissistic(n) {
    return String(n).split('').reduce((acc, digit) => acc + Number.parseInt(digit, 10) ** String(n).length, 0) === n;
}
import { assertEquals } from '../testHelper.js';
assertEquals(isNarcissistic(1), true, "1 is narcissistic")
assertEquals(isNarcissistic(5), true, "5 is narcissistic")
assertEquals(isNarcissistic(7), true, "7 is narcissistic")
assertEquals(isNarcissistic(153), true, "153 is narcissistic")
assertEquals(isNarcissistic(370), true, "370 is narcissistic")
assertEquals(isNarcissistic(371), true, "371 is narcissistic")
assertEquals(isNarcissistic(1634), true, "1634 is narcissistic")
assertEquals(isNarcissistic(9004), false)
assertEquals(isNarcissistic(2546), false)
assertEquals(isNarcissistic(2124), false)
assertEquals(isNarcissistic(8345), false)
~~~
