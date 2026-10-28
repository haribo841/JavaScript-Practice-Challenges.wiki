# 289 Return Last Item

Create a function that returns the last value of the last item in an array or string.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/289%20Return%20Last%20Item.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/289 Return Last Item.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that returns the last value of the last item in an array or string.
function lastItem(input) {
    return input.length > 0 ? input[input.length - 1] : undefined
}
import { assertEquals } from '../testHelper.js';
assertEquals(lastItem([0, 4, 19, 34, 50, -9, 2]), 2)
assertEquals(lastItem(["Hello", "There", "JavaScript", "User"]), "User")
assertEquals(lastItem([]), undefined)
assertEquals(lastItem([true, false, false, true]), true)
assertEquals(lastItem([(5, 0), (0, 5, 6, 7), (3, 5, 67, 7), (0, -9, 3, 45, 5)]), (0, -9, 3, 45, 5))
assertEquals(lastItem("JavaScript is a great programming langauge."), ".")
assertEquals(lastItem(["H", "E", "L", "L", "O"]), "O")
assertEquals(lastItem("The quick brown fox jumped over the lazy dog"), "g")
assertEquals(lastItem(""), undefined)
~~~
