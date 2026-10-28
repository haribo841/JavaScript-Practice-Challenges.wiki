# 201 Boolean to String Conversion

Create a function that takes a boolean variable flag and returns it as a string.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/201%20Boolean%20to%20String%20Conversion.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/201 Boolean to String Conversion.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes a boolean variable flag and returns it as a string.
function boolToString(flag) {
    return flag.toString();
}
import { assertEquals } from '../testHelper.js';
assertEquals(boolToString(true), "true")
assertEquals(boolToString(false), "false")
~~~
