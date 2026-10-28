# 203 Odd Up, Even Down

Create a function that goes through the array, incrementing (+1) for each odd-valued number and decrementing (-1) for each even-valued number.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/203%20Odd%20Up%2C%20Even%20Down.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/203 Odd Up, Even Down.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that goes through the array, incrementing (+1) for each odd-valued number and decrementing (-1) for each even-valued number.
function transform(arr) {
    return arr.map(x => x % 2 === 0 ? x - 1 : x + 1);
}
import { assertEquals } from '../testHelper.js';
assertEquals(transform([1, 2, 3, 4, 5]), [2, 1, 4, 3, 6])
assertEquals(transform([3, 3, 4, 3]), [4, 4, 3, 4])
assertEquals(transform([2, 2, 0, 8, 10]), [1, 1, -1, 7, 9])
assertEquals(transform([9, 13, 15, 5, 2, 11]), [10, 14, 16, 6, 1, 12])
~~~
