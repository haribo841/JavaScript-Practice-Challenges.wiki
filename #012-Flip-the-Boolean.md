# 012 Flip the Boolean

Create a function that reverses a boolean value and returns the string "boolean expected" if another variable type is given.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/012%20Flip%20the%20Boolean.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/012 Flip the Boolean.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

The mixed return types are part of this exercise's contract and are declared explicitly in JSDoc. Boolean outputs remain booleans; they are not converted to strings to satisfy a static-analysis rule.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that reverses a boolean value and returns the string "boolean expected" if another variable type is given.
/**
 * @param {unknown} bool Value to validate and reverse.
 * @returns {boolean | "boolean expected"} Reversed boolean or the required validation message.
 */
function reverse(bool) {
    if (typeof (bool) === "boolean") return !bool;
    return "boolean expected";
}
import * as Test from '../testHelper.js';
Test.assertEquals(reverse(false), true)
Test.assertEquals(reverse(true), false)
Test.assertEquals(reverse(0), "boolean expected")
Test.assertEquals(reverse(null), "boolean expected")
Test.assertEquals(reverse(undefined), "boolean expected")
Test.assertEquals(reverse({}), "boolean expected")
Test.assertEquals(reverse("false"), "boolean expected")
Test.assertEquals(reverse([]), "boolean expected")
Test.assertEquals(reverse(1), "boolean expected")
~~~
