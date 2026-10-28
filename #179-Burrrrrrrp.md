# 179 Burrrrrrrp

Create a function that returns the string "Burp" with the amount of "r's" determined by the input parameters of the function.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/179%20Burrrrrrrp.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/179 Burrrrrrrp.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that returns the string "Burp" with the amount of "r's" determined by the input parameters of the function.
function longBurp(num) {
    return "Bu" + "r".repeat(num) + "p";
}
import { assertEquals } from '../testHelper.js';
assertEquals(longBurp(3), "Burrrp")
assertEquals(longBurp(5), "Burrrrrp")
assertEquals(longBurp(9), "Burrrrrrrrrp")
assertEquals(longBurp(10), "Burrrrrrrrrrp")
assertEquals(longBurp(13), "Burrrrrrrrrrrrrp")
assertEquals(longBurp(18), "Burrrrrrrrrrrrrrrrrrp")
assertEquals(longBurp(1), "Burp")
~~~
