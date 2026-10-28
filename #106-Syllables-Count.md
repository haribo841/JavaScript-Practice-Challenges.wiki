# 106 Syllables Count

Create a function that counts the number of syllables a word has.

Each syllable is separated with a dash -.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/106%20Syllables%20Count.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/106 Syllables Count.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that counts the number of syllables a word has.
//Each syllable is separated with a dash -.
function numberSyllables(word) {
    return word.split('-').length;
}
import { assertEquals } from '../testHelper.js';
assertEquals(numberSyllables("buf-fet"), 2);
assertEquals(numberSyllables("beau-ti-ful"), 3);
assertEquals(numberSyllables("mon-u-men-tal"), 4);
assertEquals(numberSyllables("on-o-mat-o-poe-ia"), 6);
assertEquals(numberSyllables("o-ver-ly"), 3);
assertEquals(numberSyllables("pas-try"), 2);
assertEquals(numberSyllables("flu-id"), 2);
assertEquals(numberSyllables("syl-la-ble"), 3);
~~~
