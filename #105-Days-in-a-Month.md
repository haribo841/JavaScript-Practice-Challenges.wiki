# 105 Days in a Month

Create a function that takes the month and year (as integers) and returns the number of days in that month.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/105%20Days%20in%20a%20Month.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/105 Days in a Month.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes the month and year (as integers) and returns the number of days in that month.
function days(month, year) {
    return new Date(year, month, 0).getDate();
}
import { assertEquals } from '../testHelper.js';
assertEquals(days(1, 2018), 31, 'Should show the correct day amount for January');
assertEquals(days(2, 2018), 28, 'Should show the correct day amount for February on a non-leap year');
assertEquals(days(3, 2018), 31, 'Should show the correct day amount for March');
assertEquals(days(4, 2018), 30, 'Should show the correct day amount for April');
assertEquals(days(5, 2018), 31, 'Should show the correct day amount for May');
assertEquals(days(6, 2018), 30, 'Should show the correct day amount for June');
assertEquals(days(7, 2018), 31, 'Should show the correct day amount for July');
assertEquals(days(8, 2018), 31, 'Should show the correct day amount for August');
assertEquals(days(9, 2018), 30, 'Should show the correct day amount for September');
assertEquals(days(10, 2018), 31, 'Should show the correct day amount for October');
assertEquals(days(11, 2018), 30, 'Should show the correct day amount for November');
assertEquals(days(12, 2018), 31, 'Should show the correct day amount for December');
assertEquals(days(2, 2004), 29, 'Should show the correct day amount for February on a leap year that is divisible by 4 but not 100');
assertEquals(days(2, 1800), 28, 'Should show the correct day amount for February on a leap year that is divisible by 100 but not 400 ');
assertEquals(days(2, 1600), 29, 'Should show the correct day amount for February on a leap year that is divisible by 100 and 400');
~~~
