# 296 Destructuring3

There is an easy way to assign to array values to the nth index by using rest parameter syntax.

var [head, tail] = [1, 2, 3, 4]

console.log(head) // outputs  1

console.log(tail) // outputs 2

But how could I make tail = [2, 3, 4] instead of tail = 2 ?

Change the string so that it will evaluate to head = 1 and tail = [2, 3, 4]

Use the Rest element

const str = '[head, tail] = [1, 2, 3, 4]'

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/296%20Destructuring3.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/296 Destructuring3.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//There is an easy way to assign to array values to the nth index by using rest parameter syntax.
//var [head, tail] = [1, 2, 3, 4]
//console.log(head) // outputs  1
//console.log(tail) // outputs 2
//But how could I make tail = [2, 3, 4] instead of tail = 2 ?
// Change the string so that it will evaluate to head = 1 and tail = [2, 3, 4]
// Use the Rest element
//const str = '[head, tail] = [1, 2, 3, 4]'
const str = '[head, ...tail] = [1, 2, 3, 4]'
import { assertEquals } from '../testHelper.js';
const [head, ...tail] = [1, 2, 3, 4]

const validString = (str) => {
	return /\.\.\./.test(str) ? "rest" : false
}

const validArray = (str) => {
	return /\[\s*1\s*,\s*2\s*,\s*3\s*,\s*4\s*\]$/.test(str) ? "array" : false
}

assertEquals(validString(str), "rest", "You need to use the Rest element.")
assertEquals(validArray(str), "array", "[1, 2, 3, 4] should remain untouched.")
assertEquals(head, 1, "head should equal to 1")
assertEquals(tail, [2, 3, 4], "tail should equal to [2, 3, 4]")
~~~
