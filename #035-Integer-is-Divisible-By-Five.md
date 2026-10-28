# 035 Integer is Divisible By Five

Create a function that returns true if an integer is evenly divisible by 5, and false otherwise.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/035%20Integer%20is%20Divisible%20By%20Five.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/035 Integer is Divisible By Five.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that returns true if an integer is evenly divisible by 5, and false otherwise.
function divisibleByFive(n) {
    return n % 5 === 0;
}
import * as Test from '../testHelper.js';
Test.assertEquals(divisibleByFive(7), false)
Test.assertEquals(divisibleByFive(5), true)
Test.assertEquals(divisibleByFive(15), true)
Test.assertEquals(divisibleByFive(33), false)
Test.assertEquals(divisibleByFive(-18), false)
Test.assertEquals(divisibleByFive(999), false)
Test.assertEquals(divisibleByFive(2), false)
~~~

## Historical reference notes

<details>
<summary>Cross-language explanation preserved from the study materials</summary>

Reference file: `#028 Integer is Divisible By Five.txt`. These older notes use a separate numbering scheme and may describe C# code, external diagrams or benchmark timings. They are reference material, not measured JavaScript performance. The current implementation and assertions above are authoritative.

~~~text
# [Check if an Integer is Divisible By Five](https://edabit.com/challenge/TreSPhQnP8ta8kFFT)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

math numbers validation

Create a function that returns `true` if an integer is evenly divisible by 5, and `false` otherwise.

`divisibleByFive(5) ➞ true`

`divisibleByFive(-55) ➞ true`

`divisibleByFive(37) ➞ false`

Don't forget to `return` the result.

### Time Complexity:
The time complexity of `divisibleByFive` is _O(1)_, or constant time. The function performs a single modulus operation (`num % 5`), which completes in constant time, regardless of the value of `num`.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input parameter (`num`) and the return value (a boolean). There is no additional memory allocation that scales with the input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:udLNAaow)

//Create a function that returns true if an integer is evenly divisible by 5, and false otherwise.
using BenchmarkDotNet.Attributes;
using System;

namespace Challenges
{
    public class Program28b
    {
        public static bool DivisibleByFive(int n) => n % 5 == 0;
    }
    public class BenchmarkProgram28b
    {
        [Benchmark]
        [Arguments(7)]
        [Arguments(5)]
        [Arguments(15)]
        [Arguments(33)]
        [Arguments(-18)]
        [Arguments(999)]
        [Arguments(2)]
        public bool DivisibleByFive(int n) => Program28b.DivisibleByFive(n);
    }
}

using System;
using System;
using Challenges.Edabit;
using NUnit.Framework;

namespace Tests
{
    [TestFixture]
    public class Tests28b
    {
        [Test]
        [TestCase(7, false, TestName = "{0} is not divisible by 5")]
        [TestCase(5, true, TestName = "{0} is evenly divisible by 5")]
        [TestCase(15, true, TestName = "{0} is evenly divisible by 5")]
        [TestCase(33, false, TestName = "{0} is not divisible by 5")]
        [TestCase(-18, false, TestName = "{0} is not divisible by 5")]
        [TestCase(999, false, TestName = "{0} is not divisible by 5")]
        [TestCase(2, false, TestName = "{0} is not divisible by 5")]
        public void DivisibleByFive(int x, bool expectedResult)
        {
            bool result = Program28b.DivisibleByFive(x);
            Assert.That(result, Is.EqualTo(expectedResult));
        }
    }
}
~~~

</details>
