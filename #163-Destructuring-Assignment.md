# 163 Destructuring Assignment

You can assign variables from arrays like this:
arr = [1, 2, 8]
first, , last = arr

first = lst[0]

last = lst[arr.length - 1]

console.log(first) ➞ outputs 1
console.log(last) ➞ outputs 8
Using Destructuring Assignment,
your task is to unpack the arrays writeyourcodehere into three variables,
first, a variable to ignore all middle values and last.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/163%20Destructuring%20Assignment.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/163 Destructuring Assignment.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
/*You can assign variables from arrays like this:
arr = [1, 2, 8]
first, , last = arr

first = lst[0]

last = lst[arr.length - 1]

console.log(first) ➞ outputs 1
console.log(last) ➞ outputs 8
Using Destructuring Assignment,
your task is to unpack the arrays writeyourcodehere into three variables,
first, a variable to ignore all middle values and last.*/
const [first, , , , , , , last] = [1, 2, 3, 4, 5, 6, 7, 8]
import { assertEquals } from '../testHelper.js';
assertEquals(first, 1)
assertEquals(last, 8)
~~~
