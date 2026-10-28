# 278 Object Contain a Given Key

Write a function that returns true if a hash contains the specified key, and false otherwise.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/278%20Object%20Contain%20a%20Given%20Key.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/278 Object Contain a Given Key.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Write a function that returns true if a hash contains the specified key, and false otherwise.
function hasKey(obj, key) {
    return obj.hasOwnProperty(key);
}
import { assertEquals } from '../testHelper.js';
assertEquals(hasKey({ pot: 1, tot: 2, not: 3 }, "not"), true)
assertEquals(hasKey({ craves: true, midnight: true, snack: true }, "morning"), false)
assertEquals(hasKey({ a: 44, b: 45, c: 46 }, "d"), false)
assertEquals(hasKey({ a: "z", b: "y", c: "x" }, "c"), true)
~~~
