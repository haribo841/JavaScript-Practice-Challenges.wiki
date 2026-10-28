# 160 Count the Syllables

Create a function that returns the number of syllables in a simple string.

The string is made up of short repeated words like "Lalalalalalala"(which would have 7 syllables).

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/160%20Count%20the%20Syllables.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/160 Count the Syllables.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that returns the number of syllables in a simple string.
//The string is made up of short repeated words like "Lalalalalalala"(which would have 7 syllables).
function countSyllables(str) {
    return str.length / 2;
}
import { assertEquals } from '../testHelper.js';
assertEquals(countSyllables("Hehehehehehe"), 6)
assertEquals(countSyllables("bobobobobobobobo"), 8)
assertEquals(countSyllables("NANANANA"), 4)
assertEquals(countSyllables("lelelele"), 4)
assertEquals(countSyllables("momomomomomomomomo"), 9)
assertEquals(countSyllables("WiWiWiWiWiWiWiWiWiWi"), 10)
assertEquals(countSyllables("RURURURURURUrurururuRURU"), 12)
assertEquals(countSyllables("go"), 1)
assertEquals(countSyllables("dede"), 2)
~~~
