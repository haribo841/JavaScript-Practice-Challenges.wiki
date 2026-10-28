# 018 Basketball Points

You are counting points for a basketball game,

given the amount of 3-pointers scored and 2-pointers scored,

find the final points for the team and return that value

([2 -pointers scored, 3-pointers scored]).

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/018%20Basketball%20Points.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/018 Basketball Points.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//You are counting points for a basketball game,
//given the amount of 3-pointers scored and 2-pointers scored,
//find the final points for the team and return that value
//([2 -pointers scored, 3-pointers scored]).
function points(twoPointers, threePointers) {
    return twoPointers * 2 + threePointers * 3;
}
import * as Test from '../testHelper.js';
Test.assertEquals(points(1, 1), 5)
Test.assertEquals(points(1, 2), 8)
Test.assertEquals(points(2, 1), 7)
Test.assertEquals(points(2, 2), 10)
Test.assertEquals(points(69, 420), 1398)
~~~
