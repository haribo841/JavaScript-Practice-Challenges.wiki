# 041 Multiple of 100

Create a function that takes an integer and returns true if it's divisible by 100, otherwise return false.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/041%20Multiple%20of%20100.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/041 Multiple of 100.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes an integer and returns true if it's divisible by 100, otherwise return false.
function divisible(num) {
    return num % 100 === 0;
}
import * as Test from '../testHelper.js';
Test.assertEquals(divisible(1), false)
Test.assertEquals(divisible(100), true)
Test.assertEquals(divisible(1000), true)
Test.assertEquals(divisible(111000), true)
Test.assertEquals(divisible(-1), false, "Don't forget negatives.")
Test.assertEquals(divisible(0), true, "Cover the 0 cases.")
Test.assertEquals(divisible(-100), true, "-100 is divisible by 100.")
~~~

## Historical reference notes

<details>
<summary>Cross-language explanation preserved from the study materials</summary>

Reference file: `#034 Multiple of 100.txt`. These older notes use a separate numbering scheme and may describe C# code, external diagrams or benchmark timings. They are reference material, not measured JavaScript performance. The current implementation and assertions above are authoritative.

~~~text
# [Multiple of 100](https://edabit.com/challenge/66qdAQ97ensseygrk)
Published by [supafly](https://edabit.com/user/A9TzwKhGsRfk2D2sk)

algebra conditions math validation

Create a function that takes an integer and returns `true` if it's divisible by 100, otherwise return `false`.

`Divisible(1) ➞ false`

`Divisible(1000) ➞ true`

`Divisible(100) ➞ true`

Don't forget to `return` the result.

### Time Complexity:
The time complexity of `divisibleByHundred` is _O(1)_, or constant time. The function performs a single modulus operation and comparison, which complete in constant time regardless of the input value.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input parameter (`number`) and the return value (a boolean). No additional memory is allocated that scales with the input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:o5HoYAQS)

//Create a function that takes an integer and returns true if it's divisible by 100, otherwise return false.
using BenchmarkDotNet.Attributes;
using System;

namespace Challenges
{
    public class Program34
    {
        public static bool Divisible(int number) => number % 100 == 0;
    }
    public class BenchmarkProgram34
    {
        [Benchmark]
        [Arguments(1)]
        [Arguments(100)]
        [Arguments(1000)]
        [Arguments(111000)]
        [Arguments(-1)]
        [Arguments(0)]
        [Arguments(-100)]
        public bool Divisible(int number) => Program34.Divisible(number);
    }
}

using Challenges.Edabit;
using NUnit.Framework;
using System;

namespace Tests
{
    [TestFixture]
    public class Tests34
    {
        [Test]
        [TestCase(1, false)]
        [TestCase(100, true)]
        [TestCase(1000, true)]
        [TestCase(111000, true)]
        [TestCase(-1, false)]
        [TestCase(0, true)]
        [TestCase(-100, true)]
        public static void DivisibleTest(int number, bool expectedResult)
        {
            bool result = Program34.Divisible(number);
            Assert.That(result, Is.EqualTo(expectedResult));
        }
    }
}
~~~

</details>
