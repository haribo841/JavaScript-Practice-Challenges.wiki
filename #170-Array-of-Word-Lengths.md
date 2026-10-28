# 170 Array of Word Lengths

Create a function that takes an array of words and transforms it into an array of each word's length.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/170%20Array%20of%20Word%20Lengths.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/170 Array of Word Lengths.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes an array of words and transforms it into an array of each word's length.
function wordLengths(arr) {
    return arr.map(x => x.length);
}
import { assertEquals } from '../testHelper.js';
assertEquals(wordLengths(["hello", "world"]), [5, 5], "Example #1")
assertEquals(wordLengths(["Halloween", "Thanksgiving", "Christmas"]), [9, 12, 9], "Example #2")
assertEquals(wordLengths(["She", "sells", "seashells", "down", "by", "the", "seashore"]), [3, 5, 9, 4, 2, 3, 8], "Example #3")
assertEquals(wordLengths(["Indiana", "Jones", "and", "the", "Temple", "of", "Doom"]), [7, 5, 3, 3, 6, 2, 4])
assertEquals(wordLengths(["Programming", "is", "fun"]), [11, 2, 3])
~~~
