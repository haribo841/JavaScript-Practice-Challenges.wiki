# 070 String to Integer and Vice Versa

Write two functions:

toInt() : A function to convert a string to an integer.

toStr() : A function to convert an integer to a string.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/070%20String%20to%20Integer%20and%20Vice%20Versa.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/070 String to Integer and Vice Versa.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Write two functions:
//toInt() : A function to convert a string to an integer.
//toStr() : A function to convert an integer to a string.
function toInt(str) {
    return Number.parseInt(str, 10);
}

function toStr(int) {
    return int.toString();
}
import { assertEquals } from '../testHelper.js';
assertEquals(toInt("37"), 37)
assertEquals(toInt("113"), 113)
assertEquals(toInt("5"), 5)
assertEquals(toInt("5231"), 5231)
assertEquals(toStr(37), "37")
assertEquals(toStr(113), "113")
assertEquals(toStr(5), "5")
assertEquals(toStr(5231), "5231")
~~~
