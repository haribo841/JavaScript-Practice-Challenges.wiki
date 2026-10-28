# 270 Rotate for Max Number

Create a function which takes a number and returns the maximum value by rearranging its digits.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/270%20Rotate%20for%20Max%20Number.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/270 Rotate for Max Number.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function which takes a number and returns the maximum value by rearranging its digits.
function rotateMaxNumber(num) {
    return Number.parseInt(String(num).split('').sort((a, b) => b - a).join(''), 10);
}
import { assertEquals } from '../testHelper.js';
assertEquals(rotateMaxNumber(123), 321)
assertEquals(rotateMaxNumber(1546), 6541)
assertEquals(rotateMaxNumber("001"), 100)
assertEquals(rotateMaxNumber(999), 999)
assertEquals(rotateMaxNumber("12345"), 54321)
assertEquals(rotateMaxNumber("00009"), 90000)
~~~
