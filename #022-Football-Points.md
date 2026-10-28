# 022 Football Points

Create a function that takes the number of wins,

draws and losses and calculates the number of points a football team has obtained so far.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/022%20Football%20Points.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/022 Football Points.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes the number of wins,
//draws and losses and calculates the number of points a football team has obtained so far.
function footballPoints(wins, draws, losses) {
    return wins * 3 + draws;
}
import * as Test from '../testHelper.js';
Test.assertEquals(footballPoints(1, 2, 3), 5)
Test.assertEquals(footballPoints(5, 5, 5), 20)
Test.assertEquals(footballPoints(1, 0, 0), 3)
Test.assertEquals(footballPoints(0, 7, 0), 7)
Test.assertEquals(footballPoints(0, 0, 15), 0)
~~~
