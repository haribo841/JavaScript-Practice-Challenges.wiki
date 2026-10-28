# 269 Nothing is Nothing

Given any number of parameters, return true if none of the arguments are falsy.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/269%20Nothing%20is%20Nothing.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/269 Nothing is Nothing.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Given any number of parameters, return true if none of the arguments are falsy.
function nothingIsNothing(...args) {
    return args.every(Boolean);
}
import { assertEquals } from '../testHelper.js';
assertEquals(nothingIsNothing(0, false, [], {}), false)
assertEquals(nothingIsNothing(33, 'Hello', (true, true, 3)), true)
assertEquals(nothingIsNothing(true, null), false)
assertEquals(nothingIsNothing(null, null), false)
assertEquals(nothingIsNothing(221), true)
assertEquals(nothingIsNothing(221, 0, 0, 0), false)
assertEquals(nothingIsNothing([221, 0, 0, 0]), true)
~~~
