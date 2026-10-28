# 198 Next Element in Arithmetic Sequence

Given a letter and an array of words, return whether the letter does not appear in any of the words.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/198%20Next%20Element%20in%20Arithmetic%20Sequence.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/198 Next Element in Arithmetic Sequence.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Given a letter and an array of words, return whether the letter does not appear in any of the words.
function forbiddenLetter(char, arr) {
    return arr.every(word => !word.includes(char));
}
import { assertEquals } from '../testHelper.js';
assertEquals(forbiddenLetter('e', ['rinse', 'and', 'repeat']), false)
assertEquals(forbiddenLetter('d', ['python', 'javascript', 'ruby', 'fortran']), true)
assertEquals(forbiddenLetter('a', ['spoon', 'fork', 'knife']), true)
assertEquals(forbiddenLetter('b', ['test', 'dot', 'assert', 'equals']), true)
assertEquals(forbiddenLetter('i', ['rock', 'paper', 'scissors']), false)
assertEquals(forbiddenLetter('t', []), true)
~~~
