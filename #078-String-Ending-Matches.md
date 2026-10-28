# 078 String Ending Matches

Create a function that takes a string (a random name).

If the last character of the name is an "n", return true, otherwise return false.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/078%20String%20Ending%20Matches.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/078 String Ending Matches.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes a string (a random name).
//If the last character of the name is an "n", return true, otherwise return false.
function isLastCharacterN(word) {
    return word.charAt(word.length - 1).toLowerCase() === 'n';
}
import { assertEquals } from '../testHelper.js';
assertEquals(isLastCharacterN("Aiden"), true)
assertEquals(isLastCharacterN("Roxy"), false)
assertEquals(isLastCharacterN("Bert"), false)
assertEquals(isLastCharacterN("Dean"), true)
assertEquals(isLastCharacterN("Ian"), true)
assertEquals(isLastCharacterN("Brian"), true)
assertEquals(isLastCharacterN("Daniel"), false)
~~~
