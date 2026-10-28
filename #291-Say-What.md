# 291 Say What

Given an object, return a string that concatenates all the values and adds the 2nd key at the end.

Make sure you keep an empty space between them but not at the beginning or end of the string.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/291%20Say%20What.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/291 Say What.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Given an object, return a string that concatenates all the values and adds the 2nd key at the end.
//Make sure you keep an empty space between them but not at the beginning or end of the string.
function sayWhat(obj) {
    return `${obj[1]} ${obj[2]} ${obj[3]} ${obj[2]}`;
}
import { assertEquals } from '../testHelper.js';
const sampleNumber = 42;
const obj = { 1: "Mommy", 2: "please", 3: "help" }
const obj2 = { 1: sampleNumber, 2: "innocent", 3: "is" }
assertEquals(sayWhat(obj), "Mommy please help please")
assertEquals(sayWhat(obj2), `${obj2[1]} innocent is innocent`)
~~~
