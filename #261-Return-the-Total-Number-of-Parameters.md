# 261 Return the Total Number of Parameters

Create a function that returns the total number of parameters passed in.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/261%20Return%20the%20Total%20Number%20of%20Parameters.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/261 Return the Total Number of Parameters.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that returns the total number of parameters passed in.
function numberArgs(/* fill-in */) {
    return arguments.length
}
import { assertEquals } from '../testHelper.js';
assertEquals(numberArgs('a', 'b', 'c'), 3)
assertEquals(numberArgs(10, 20, 30, 40, 50), 5)
assertEquals(numberArgs('x', 'y'), 2)
assertEquals(numberArgs(), 0)
~~~
