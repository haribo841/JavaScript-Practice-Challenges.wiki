# 301 Slice Check Repeat Concatenate

Create a function that takes a string; we'll say that the front is the first three characters of the string.

If the string length is less than three characters, the front is whatever is there.

Return a new string, which is three copies of the front.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/301%20Slice%20Check%20Repeat%20Concatenate.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/301 Slice Check Repeat Concatenate.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes a string; we'll say that the front is the first three characters of the string.
//If the string length is less than three characters, the front is whatever is there.
//Return a new string, which is three copies of the front.
function frontThree(str) {
    return str.length < 3 ? str.repeat(3) : str.slice(0, 3).repeat(3)
}
import { assertEquals } from '../testHelper.js';
assertEquals(frontThree('Python'), 'PytPytPyt', 'Simple string#1')
assertEquals(frontThree('Chocolate'), 'ChoChoCho', 'Simple strin#2')
assertEquals(frontThree('duh'), 'duhduhduh', '3 characters string')
assertEquals(frontThree('Sportsmanship'), 'SpoSpoSpo', 'Generic string')
assertEquals(frontThree('ab'), 'ababab', '2 characters string')
assertEquals(frontThree('a'), 'aaa', '1 characters string')
assertEquals(frontThree(''), '', 'Empty string')
~~~
