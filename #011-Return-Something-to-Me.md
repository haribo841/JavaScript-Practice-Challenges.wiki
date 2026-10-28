# 011 Return Something to Me

Write a function that returns the string "something" joined with a space " " and the given argument a.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/011%20Return%20Something%20to%20Me.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/011 Return Something to Me.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Write a function that returns the string "something" joined with a space " " and the given argument a.
function giveMeSomething(a) {
    return `something ${a}`;
}
import * as Test from '../testHelper.js';
Test.assertEquals(giveMeSomething("a"), "something a")
Test.assertEquals(giveMeSomething("is cooking"), "something is cooking")
Test.assertEquals(giveMeSomething(" is cooking"), "something  is cooking")
~~~
