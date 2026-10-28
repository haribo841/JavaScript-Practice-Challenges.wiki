# 222 Return the First and Last Elements in an Array

Create a function that takes an array of values and returns the first and last values in a new array.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/222%20Return%20the%20First%20and%20Last%20Elements%20in%20an%20Array.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/222 Return the First and Last Elements in an Array.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes an array of values and returns the first and last values in a new array.
function firstLast(arr) {
    return [arr[0], arr[arr.length - 1]];
}
import { assertEquals } from '../testHelper.js';
assertEquals(firstLast([5, 10, 15, 20, 25]), [5, 25])
assertEquals(firstLast(["edabit", 13, null, false, true]), ["edabit", true])
assertEquals(firstLast([undefined, 4, "6", "hello", null]), [undefined, null])
assertEquals(firstLast(["hello", "edabit", "dot", "com"]), ["hello", "com"])
assertEquals(firstLast([3, 2, 1]), [3, 1])
assertEquals(firstLast(["one", "two"]), ["one", "two"])
assertEquals(firstLast([false, false, true, false, false, true, false]), [false, false])
~~~
