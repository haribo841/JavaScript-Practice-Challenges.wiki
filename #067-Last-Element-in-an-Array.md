# 067 Last Element in an Array

Create a function that accepts an array and returns the last item in the array.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/067%20Last%20Element%20in%20an%20Array.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/067 Last Element in an Array.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that accepts an array and returns the last item in the array.
function getLastItem(arr) {
    return arr[arr.length - 1];
}
import { assertEquals } from '../testHelper.js';
assertEquals(getLastItem(['Cat', 'Dog', 'Duck']), 'Duck')
assertEquals(getLastItem([1, 2, 3]), 3)
assertEquals(getLastItem([undefined]))
assertEquals(getLastItem([true, false, false, true]), true)
assertEquals(getLastItem([7, 'String', false, undefined, null]), null)
assertEquals(getLastItem([false]), false)
assertEquals(getLastItem([undefined, undefined, undefined]), undefined)
assertEquals(getLastItem([1, 2, 3, 56, 87, 23, 65, 45]), 45)
assertEquals(getLastItem(['Apple', 'Orange', undefined]), undefined)
assertEquals(getLastItem([true, false, 'Apple']), 'Apple')
assertEquals(getLastItem([null, null, null]), null)
assertEquals(getLastItem([1]), 1)
~~~
