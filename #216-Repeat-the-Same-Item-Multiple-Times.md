# 216 Repeat the Same Item Multiple Times

Create a function that takes two arguments (item, times).

The first argument(item) is the item that needs repeating while

the second argument(times) is the number of times the item is to be repeated.

Return the result in an array.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/216%20Repeat%20the%20Same%20Item%20Multiple%20Times.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/216 Repeat the Same Item Multiple Times.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes two arguments (item, times).
//The first argument(item) is the item that needs repeating while
//the second argument(times) is the number of times the item is to be repeated.
//Return the result in an array.
function repeat(item, times) {
    return new Array(times).fill(item);
}
import { assertEquals } from '../testHelper.js';
assertEquals(repeat("edabit", 3), ["edabit", "edabit", "edabit"]);
assertEquals(repeat(13, 5), [13, 13, 13, 13, 13]);
assertEquals(repeat("7", 2), ["7", "7"]);
assertEquals(repeat("2 0 1 8", 1), ["2 0 1 8"]);
assertEquals(repeat("tom dick and harry", 6), ["tom dick and harry", "tom dick and harry", "tom dick and harry", "tom dick and harry", "tom dick and harry", "tom dick and harry"]);
assertEquals(repeat(0, 1), [0]);
assertEquals(repeat(0, 0), []);
assertEquals(repeat("z", 0), []);
~~~
