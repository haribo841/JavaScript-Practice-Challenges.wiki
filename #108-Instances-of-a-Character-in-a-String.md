# 108 Instances of a Character in a String

Create a function that takes two strings as arguments and returns the number of times the first string (the single character) is found in the second string.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/108%20Instances%20of%20a%20Character%20in%20a%20String.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/108 Instances of a Character in a String.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes two strings as arguments and returns the number of times the first string (the single character) is found in the second string.
function charCount(myChar, str) {
    return str.split(myChar).length - 1;
}
import { assertEquals } from '../testHelper.js';
assertEquals(charCount('a', 'edabit'), 1)
assertEquals(charCount('b', 'big fat bubble'), 4)
assertEquals(charCount('c', 'Chamber of secrets'), 1)
assertEquals(charCount('f', 'frank and his friends have offered five foxes for sale'), 7)
assertEquals(charCount('x', 'edabit'), 0)
assertEquals(charCount('a', 'Adam and Eve bit the apple and found a snake'), 6)
assertEquals(charCount('s', 'sssssssssssssssssssssssss'), 25)
assertEquals(charCount('7', '10795426697'), 2)
~~~
