# 069 Add, Subtract, Multiply or Divide

Write a function that takes two numbers and returns if they should be added, subtracted, multiplied or divided to get 24.

If none of the operations can give 24, return null.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/069%20Add%2C%20Subtract%2C%20Multiply%20or%20Divide.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/069 Add, Subtract, Multiply or Divide.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Write a function that takes two numbers and returns if they should be added, subtracted, multiplied or divided to get 24.
//If none of the operations can give 24, return null.
function operation(num1, num2) {
    if (num1 + num2 === 24) {
        return "added";
    } else if (num1 - num2 === 24) {
        return "subtracted";
    } else if (num1 * num2 === 24) {
        return "multiplied";
    } else if (num1 / num2 === 24) {
        return "divided";
    } else return null;
}
import { assertEquals } from '../testHelper.js';
assertEquals(operation(12, 12), "added")
assertEquals(operation(100, 76), "subtracted")
assertEquals(operation(6, 4), "multiplied")
assertEquals(operation(528, 22), "divided")
assertEquals(operation(10, 12), null)
~~~
