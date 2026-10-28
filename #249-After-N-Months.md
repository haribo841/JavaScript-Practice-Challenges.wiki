# 249 After N Months

Create a function that takes in year and months as input, then return what year it would be after n-months have elapsed.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/249%20After%20N%20Months.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/249 After N Months.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes in year and months as input, then return what year it would be after n-months have elapsed.
function afterNMonths(year, months) {
    if (months === undefined) return "month missing";
    if (year === undefined) return "year missing";
    return year + Math.floor(months / 12);
}
import { assertEquals } from '../testHelper.js';
assertEquals(afterNMonths(2020, 24), 2022)
assertEquals(afterNMonths(1832, 2), 1832)
assertEquals(afterNMonths(1444, 60), 1449)
assertEquals(afterNMonths(2020, undefined), "month missing")
assertEquals(afterNMonths(undefined, 2), "year missing")
assertEquals(afterNMonths(1444, 65), 1449)
~~~
