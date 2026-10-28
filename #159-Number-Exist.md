# 159 Number Exist

Create a function which validates whether a given number exists, and could represent a real life quantity.

Inputs will be given as a string.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/159%20Number%20Exist.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/159 Number Exist.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function which validates whether a given number exists, and could represent a real life quantity.
//Inputs will be given as a string.
function validStrNumber(n) {
    return /^(\d+|\d*\.\d+)$/.test(n);
}
import { assertEquals } from '../testHelper.js';
assertEquals(validStrNumber("3.2"), true)
assertEquals(validStrNumber("324"), true)
assertEquals(validStrNumber("54..4"), false)
assertEquals(validStrNumber("number"), false)
assertEquals(validStrNumber(".5"), true)
assertEquals(validStrNumber("03"), true)
assertEquals(validStrNumber("3.e"), false)
assertEquals(validStrNumber("1234321"), true)
assertEquals(validStrNumber(".42.3"), false)
assertEquals(validStrNumber("0000000"), true)
assertEquals(validStrNumber("000.000"), true)
~~~
