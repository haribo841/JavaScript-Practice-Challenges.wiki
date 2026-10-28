# 153 Concatenating First and Last Character of a String

Create a function that takes a string and returns the concatenated first and last character.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/153%20Concatenating%20First%20and%20Last%20Character%20of%20a%20String.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/153 Concatenating First and Last Character of a String.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes a string and returns the concatenated first and last character.
function firstLast(name) {
    return name.charAt(0) + name.charAt(name.length - 1);
}
import { assertEquals } from '../testHelper.js';
assertEquals(firstLast("ganesh"), "gh")
assertEquals(firstLast("kali"), "ki")
assertEquals(firstLast("shiva"), "sa")
assertEquals(firstLast("vishnu"), "vu")
assertEquals(firstLast("durga"), "da")
assertEquals(firstLast("brahma"), "ba")
~~~
