# 000 Hello world

Return the string "hello world". The current assertion checks that exact value. The historical filename contains "True", but this implementation is a greeting exercise, not a Boolean-returning function.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/000%20True.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/000 True.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
function hello() {
    return "hello world";
}
import * as Test from '../testHelper.js';
Test.assertEquals(hello(), "hello world", "Did you *return* the result?");
~~~
