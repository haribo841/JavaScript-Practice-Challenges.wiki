# 100 Find the Index0

Create a function that takes an array and a string as arguments and returns the index of the string.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/100%20Find%20the%20Index0.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/100 Find the Index0.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes an array and a string as arguments and returns the index of the string.
function findIndex(arr, str) {
    return arr.indexOf(str);
}
import { assertEquals } from '../testHelper.js';
assertEquals(findIndex(['abc', 'ghj', 'banana', 'grape'], 'grape'), 3)
assertEquals(findIndex(['a', 'b', 'c', 'd', 'e', 'f'], 'f'), 5)
assertEquals(findIndex(['hi', 'edabit.com', 'testcase', 'validstring'], 'edabit.com'), 1)
~~~
