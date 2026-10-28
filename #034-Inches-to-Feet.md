# 034 Inches to Feet

Create a function that accepts a measurement value in inches and returns the equivalent of the measurement value in feet.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/034%20Inches%20to%20Feet%20.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/034 Inches to Feet .js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that accepts a measurement value in inches and returns the equivalent of the measurement value in feet.
function inchesToFeet(inches) {
    return Math.floor(inches / 12);
}
import * as Test from '../testHelper.js';
Test.assertEquals(inchesToFeet(12), 1)
Test.assertEquals(inchesToFeet(360), 30)
Test.assertEquals(inchesToFeet(3612), 301)
Test.assertEquals(inchesToFeet(324), 27)
Test.assertEquals(inchesToFeet(3012), 251)
Test.assertEquals(inchesToFeet(11), 0)
~~~

## Historical reference notes

<details>
<summary>Cross-language explanation preserved from the study materials</summary>

Reference file: `#027 Inches to Feet.txt`. These older notes use a separate numbering scheme and may describe C# code, external diagrams or benchmark timings. They are reference material, not measured JavaScript performance. The current implementation and assertions above are authoritative.

~~~text
# [Inches to Feet](https://edabit.com/challenge/6FubtR25aQikQv4b6)
Published by [superturtle2010](https://edabit.com/user/xW7dMKo9tMju27Gir)

language_fundamentals math

Create a function that accepts a measurement value in inches and returns the equivalent of the measurement value in feet.

`inchesToFeet(324) ➞ 27`

`inchesToFeet(12) ➞ 1`

`inchesToFeet(36) ➞ 3`

If inches are under 12, return `0`.

12 inches = 1 foot.

### Time Complexity:
The time complexity of `inchesToFeet` is _O(1)_, or constant time. The function performs a single division operation, which is independent of the value of `inches`. Therefore, it completes in constant time.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space to store the input parameter (`inches`) and the return value (an integer). No additional memory is allocated that varies with the input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:FlLHTjwy)

//Create a function that accepts a measurement value in inches and returns the equivalent of the measurement value in feet.
using BenchmarkDotNet.Attributes;
using System;

namespace Challenges
{
    public class Program27
    {
        public static int InchesToFeet(int inches) => inches < 12 ? 0 : inches / 12;
    }
    public class BenchmarkProgram27
    {
        [Benchmark]
        [Arguments(12)]
        [Arguments(360)]
        [Arguments(3612)]
        [Arguments(324)]
        [Arguments(3012)]
        [Arguments(11)]
        public bool DivisibleByFive(int n) => Program28b.DivisibleByFive(n);
    }
}

using System;
using System.Drawing;
using Challenges.Edabit;
using NUnit.Framework;

namespace Tests
{
    [TestFixture]
    public class Tests27
    {
        [Test]
        [TestCase(12, 1, TestName = "{0} inches are {1} feet")]
        [TestCase(360, 30, TestName = "{0} inches are {1} feet")]
        [TestCase(3612, 301, TestName = "{0} inches are {1} feet")]
        [TestCase(324, 27, TestName = "{0} inches are {1} feet")]
        [TestCase(3012, 251, TestName = "{0} inches are {1} feet")]
        [TestCase(11, 0, TestName = "{0} inches are {1} feet")]

        public void FixedTest(int inches, int expectedResult)
        {
            int result = Program27.InchesToFeet(inches);
            Assert.That(result, Is.EqualTo(expectedResult));
        }
    }
}
~~~

</details>
