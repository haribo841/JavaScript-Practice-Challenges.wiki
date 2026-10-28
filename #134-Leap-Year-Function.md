# 134 Leap Year Function

Write a function that determines if the year is a leap year or not.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/134%20Leap%20Year%20Function.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/134 Leap Year Function.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Write a function that determines if the year is a leap year or not.
function leapYear(year) {
    return (year % 4 === 0 && year % 100 !== 0) || (year % 400 === 0);
}
import { assertEquals } from '../testHelper.js';
assertEquals(leapYear(2004), true)
assertEquals(leapYear(8), true)
assertEquals(leapYear(4), true)
assertEquals(leapYear(2019), false)
assertEquals(leapYear(1970), false)
assertEquals(leapYear(2021), false)
assertEquals(leapYear(1934), false)
assertEquals(leapYear(1874), false)
assertEquals(leapYear(1968), true)

assertEquals(leapYear(1850), false)
assertEquals(leapYear(1565), false)
assertEquals(leapYear(1920), true)
assertEquals(leapYear(1924), true)
assertEquals(leapYear(1928), true)
assertEquals(leapYear(1940), true)
~~~
