# 119 Learn Lodash

According to the lodash documentation, _.drop creates a slice of an array with n elements dropped from the beginning.

Your challenge is to write your own version using vanilla JavaScript.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/119%20Learn%20Lodash.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/119 Learn Lodash.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//According to the lodash documentation, _.drop creates a slice of an array with n elements dropped from the beginning.
//Your challenge is to write your own version using vanilla JavaScript.
function drop(arr, val = 1) {
    const newArr = [];
    const len = arr.length;
    let i = val === undefined ? 1 : val;
    while (i < len) {
        newArr.push(arr[i]);
        i += 1;
    }
    return newArr;
};
import { assertEquals } from '../testHelper.js';
assertEquals(drop([1, 2, 3], 2), [3])
assertEquals(drop([1, 2, 3], 5), [])
assertEquals(drop([1, 2, 3], 0), [1, 2, 3])
assertEquals(drop(["banana", "orange", "watermelon", "mango"], 2), ["watermelon", "mango"])
assertEquals(drop([], 2), [])
~~~
