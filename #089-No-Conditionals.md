# 089 No Conditionals

Write a function that returns 0 if the input is 1, and returns 1 if the input is 0.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/089%20No%20Conditionals.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/089 No Conditionals.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Write a function that returns 0 if the input is 1, and returns 1 if the input is 0.
function flip(y) {
    return 1 - y;
}
import { assertEquals } from '../testHelper.js';
assertEquals(flip(0), 1)
assertEquals(flip(1), 0)
~~~
