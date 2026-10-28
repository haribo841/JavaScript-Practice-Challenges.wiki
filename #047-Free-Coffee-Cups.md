# 047 Free Coffee Cups

Create a function that takes a number n and returns the nth even number beginning with 0 as the first.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/047%20Free%20Coffee%20Cups.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/047 Free Coffee Cups.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes a number n and returns the nth even number beginning with 0 as the first.
function totalCups(n) {
    return n + Math.floor(n/6);
}
import * as Test from '../testHelper.js';
Test.assertEquals(totalCups(6), 7)
Test.assertEquals(totalCups(3), 3)
Test.assertEquals(totalCups(7), 8)
Test.assertEquals(totalCups(12), 14)
Test.assertEquals(totalCups(213), 248)
Test.assertEquals(totalCups(16), 18)
~~~

## Historical reference notes

<details>
<summary>Cross-language explanation preserved from the study materials</summary>

Reference file: `#041 Free Coffee Cups.txt`. These older notes use a separate numbering scheme and may describe C# code, external diagrams or benchmark timings. They are reference material, not measured JavaScript performance. The current implementation and assertions above are authoritative.

~~~text
# [Free Coffee Cups](https://edabit.com/challenge/YwTM9ykfLskximA4h)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

algorithms logic math numbers

For each of the 6 coffee cups I buy, I get a 7th cup free. In total, I get 7 cups. Create a function that takes `n` cups bought and return the total number of cups I would get.

`TotalCups(6) ➞ 7`

`TotalCups(12) ➞ 14`

`TotalCups(213) ➞ 248`

Number of cups I bought + number of cups I got for free.

Only valid inputs will be given.

### Time Complexity:
The time complexity of this function is _O(1)_. The calculation involves basic arithmetic operations and integer division, which are constant-time operations.

### Space Complexity:
The time complexity of this function is _O(1)_. Only a single integer value is stored, with no additional data structures required.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:3Gb1zGEW)

//For each of the 6 coffee cups I buy, I get a 7th cup free. In total, I get 7 cups.
//Create a function that takes n cups bought and return the total number of cups I would get.
using BenchmarkDotNet.Attributes;
using System;

namespace Challenges
{
    public class Program41
    {
        public static int TotalCups(int n) => n / 6 + n;
    }
    public class BenchmarkProgram41
    {
        [Benchmark]
        [Arguments(6)]
        [Arguments(3)]
        [Arguments(7)]
        [Arguments(12)]
        [Arguments(213)]
        [Arguments(16)]
        public int TotalCups(int n) => Program41.TotalCups(n);
    }
}

using System;
using Challenges.Edabit;
using NUnit.Framework;
namespace Tests
{
    [TestFixture]
    public class Tests41
    {
        [TestCase(6,  7)]
        [TestCase(3,  3)]
        [TestCase(7,  8)]
        [TestCase(12, 14)]
        [TestCase(213, 248)]
        [TestCase(16, 18)]
        public void FixedTest(int n, int expectedResult)
        {
            int result = Program41.TotalCups(n);
            Assert.That(result, Is.EqualTo(expectedResult));
        }
    }
}
~~~

</details>
