# 042 Time for Milk and Cookies

Create a function that accepts a Date object and returns true if it's Christmas Eve (December 24th) and false otherwise.

Keep in mind JavaScript's Date month is 0 based, meaning December is the 11th month while January is 0.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/042%20Time%20for%20Milk%20and%20Cookies.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/042 Time for Milk and Cookies.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that accepts a Date object and returns true if it's Christmas Eve (December 24th) and false otherwise.
//Keep in mind JavaScript's Date month is 0 based, meaning December is the 11th month while January is 0.
function timeForMilkAndCookies(date) {
    return date.getMonth() === 11 && date.getDate() === 24;
}
import * as Test from '../testHelper.js';
Test.assertEquals(timeForMilkAndCookies(new Date(2013, 11, 24)), true)
Test.assertEquals(timeForMilkAndCookies(new Date(3000, 11, 24)), true)
Test.assertEquals(timeForMilkAndCookies(new Date(2154, 11, 11)), false)
Test.assertEquals(timeForMilkAndCookies(new Date(2010, 11, 2)), false)
Test.assertEquals(timeForMilkAndCookies(new Date(1980, 9, 24)), false)
~~~

## Historical reference notes

<details>
<summary>Cross-language explanation preserved from the study materials</summary>

Reference file: `#035 Time for Milk and Cookies.txt`. These older notes use a separate numbering scheme and may describe C# code, external diagrams or benchmark timings. They are reference material, not measured JavaScript performance. The current implementation and assertions above are authoritative.

~~~text
# [Is it Time for Milk and Cookies?](https://edabit.com/challenge/BZYLkZCACxhm5JX4b)
Published by [Николай](https://edabit.com/user/5ANQoBhhGDbnZ4rAQ)

dates validation

Christmas Eve is almost upon us, so naturally we need to prepare some milk and cookies for Santa! Create a function that accepts a year, month and day as integers and returns `true` if it's Christmas Eve (December 24th) and `false` otherwise.

`Date(2013, 12, 24) ➞ true`

`Date(2013, 0, 23) ➞ false`

`Date(3000, 12, 24) ➞ true`

### Time Complexity:
The time complexity of `TimeForMilkAndCookies` is _O(1)_, or constant time. It performs two comparisons (`month == 12` and `day == 24`), which execute in constant time, regardless of the input values.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires memory for the input parameters (`year`, `month`, `day`) and the return value (a boolean). There is no additional memory usage that scales with input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:QTj8554P)

//Christmas Eve is almost upon us, so naturally we need to prepare some milk and cookies for Santa!
//Create a function that accepts year, month and day as integers and returns true if it's Christmas Eve (December 24th) and false otherwise.
using BenchmarkDotNet.Attributes;
using System;

namespace Challenges
{
    public class Program35
    {
        [System.Diagnostics.CodeAnalysis.SuppressMessage("Style", "IDE0060:Usuñ nieu¿ywany parametr", Justification = "¯adne prze³adowanie metody „TimeForMilkAndCookies” nie pobiera nastêpuj¹cej liczby argumentów: 3")]
        public static bool TimeForMilkAndCookies(int year, int month, int day) => month == 12 && day == 24;
    }
    public class BenchmarkProgram35
    {
        [Benchmark]
        [Arguments(2013, 12, 24)]
        [Arguments(2013, 0, 23)]
        [Arguments(3000, 12, 24)]
        public bool TimeForMilkAndCookies(int year, int month, int day) => Program35.TimeForMilkAndCookies(year, month, day);
    }
}

using System;
using Challenges.Edabit;
using NUnit.Framework;
using static System.Runtime.InteropServices.JavaScript.JSType;
namespace Tests
{
    [TestFixture]
    public class Tests35
    {
        [Test]
        [TestCase(2013, 12, 24, true)]
        [TestCase(2013, 0, 23, false)]
        [TestCase(3000, 12, 24, true)]
        public void FixedTest(int year, int month, int day, bool expectedResult)
        {
            bool result = Program35.TimeForMilkAndCookies(year, month, day);
            Assert.That(result, Is.EqualTo(expectedResult));
        }
    }
}
~~~

</details>
