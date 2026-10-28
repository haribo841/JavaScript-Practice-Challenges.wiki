# 174 String or Integer

Create a function that checks if the argument is an integer or a string.

Return "int" if it's an integer and "str" if it's a string.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/174%20String%20or%20Integer.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/174 String or Integer.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that checks if the argument is an integer or a string.
//Return "int" if it's an integer and "str" if it's a string.
function intOrString(param) {
    return typeof param === "number" ? "int" : "str";
}
import { assertEquals } from '../testHelper.js';
assertEquals(intOrString(1), "int")
assertEquals(intOrString("HELLO"), "str")
assertEquals(intOrString("edabit"), "str")
assertEquals(intOrString(873432874), "int")
assertEquals(intOrString(5), "int")
~~~
