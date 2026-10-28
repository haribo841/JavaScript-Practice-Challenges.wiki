# 045 Check Whether a Given Number Is Odd

Write a function that takes a number n and returns the number of stacked boxes in a model n levels high, visible and invisible.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/045%20Check%20Whether%20a%20Given%20Number%20Is%20Odd.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/045 Check Whether a Given Number Is Odd.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Write a function that takes a number n and returns the number of stacked boxes in a model n levels high, visible and invisible.
function isOdd(num) {
	return num % 2 != 0;
}
import * as Test from '../testHelper.js';
Test.assertEquals(isOdd(-5), true)
Test.assertEquals(isOdd(-50), false)
Test.assertEquals(isOdd(0), false)
Test.assertEquals(isOdd(25), true)
Test.assertEquals(isOdd(-19), true)
Test.assertEquals(isOdd(12), false)
Test.assertEquals(isOdd(23), true)
Test.assertEquals(isOdd(-71), true)
~~~

## Historical reference notes

<details>
<summary>Cross-language explanation preserved from the study materials</summary>

Reference file: `#039 Check Whether a Given Number Is Odd.txt`. These older notes use a separate numbering scheme and may describe C# code, external diagrams or benchmark timings. They are reference material, not measured JavaScript performance. The current implementation and assertions above are authoritative.

~~~text
# [Fix the Error: Check Whether a Given Number Is Odd](https://edabit.com/challenge/qdvbkS9mkdztX8RRm)
Published by [MattDESTROYER](https://edabit.com/user/qvCppNAZjAkNdBSu6)

bugs data_structures numbers validation

Éowyn has written the function `IsOdd()` to check if a given number is odd or not. Unfortunately, the function does not return the correct result for all the inputs. Help her fix the error.

`IsOdd(-5) ➞ true`

`IsOdd(25) ➞ true`

`IsOdd(0) ➞ false`

All the inputs will only be integers.

### Time Complexity:
The time complexity of this function is _O(1)_ because the modulo operation and comparison are constant-time operations.

### Space Complexity:
The time complexity of this function is _O(1)_ because no additional data structures are used that scale with input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:SPK1jORG)

//Éowyn has written the function IsOdd() to check if a given number is odd or not.
//Unfortunately, the function does not return the correct result for all the inputs.
//Help her fix the error.
using BenchmarkDotNet.Attributes;
using System;

namespace Challenges
{
    public class Program39
    {
        public static bool IsOdd(int num) => num % 2 != 0;
    }
    public class BenchmarkProgram39
    {
        [Benchmark]
        [Arguments(-5)]
        [Arguments(-50)]
        [Arguments(0)]
        [Arguments(25)]
        [Arguments(-19)]
        [Arguments(12)]
        [Arguments(23)]
        [Arguments(-71)]
        public bool IsOdd(int num) => Program39.IsOdd(num);
    }
}

using System;
using Challenges.Edabit;
using NUnit.Framework;
namespace Tests
{
    [TestFixture]
    public class Tests39
    {
        [TestCase(-5, true)]
        [TestCase(-50, false)]
        [TestCase(0, false)]
        [TestCase(25, true)]
        [TestCase(-19, true)]
        [TestCase(12, false)]
        [TestCase(23, true)]
        [TestCase(-71, true)]

        public void IsOdd(int num, bool expectedResult)
        {
            bool result = Program39.IsOdd(num);
            Assert.That(result, Is.EqualTo(expectedResult));
        }
    }
}
~~~

</details>
