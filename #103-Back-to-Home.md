# 103 Back to Home

Mubashir has started his journey from home.

Given a string of directions(N = North, W = West, S = South, E = East),

he will walk for one minute in each direction.Determine whether

a set of directions will lead him back to the starting position or not.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/103%20Back%20to%20Home.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/103 Back to Home.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Mubashir has started his journey from home.
//Given a string of directions(N = North, W = West, S = South, E = East),
//he will walk for one minute in each direction.Determine whether
//a set of directions will lead him back to the starting position or not.
function backToHome(directions) {
    return (directions.split('N').length === directions.split('S').length) && (directions.split('E').length === directions.split('W').length);
}
import { assertEquals } from '../testHelper.js';
assertEquals(backToHome("NNNN"), false)
assertEquals(backToHome("NENESSWW"), true)
assertEquals(backToHome("NEESSW"), false)
assertEquals(backToHome("EEWE"), false)
assertEquals(backToHome("NNSSEEEWWWEW"), true)
assertEquals(backToHome("NNNNWW"), false)
~~~
