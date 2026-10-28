# 037 Flip the Integer Boolean

Create a function that returns the opposite of the given boolean, as a number.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/037%20Flip%20the%20Integer%20Boolean.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/037 Flip the Integer Boolean.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that returns the opposite of the given boolean, as a number.
function flipBool(b) {
    return b ? 0 : 1;
}
import * as Test from '../testHelper.js';
Test.assertEquals(flipBool(1), 0)
Test.assertEquals(flipBool(true), 0)
Test.assertEquals(flipBool(0), 1)
Test.assertEquals(flipBool(false), 1)
~~~

## Historical reference notes

<details>
<summary>Cross-language explanation preserved from the study materials</summary>

Reference file: `#030 Flip the Integer Boolean.txt`. These older notes use a separate numbering scheme and may describe C# code, external diagrams or benchmark timings. They are reference material, not measured JavaScript performance. The current implementation and assertions above are authoritative.

~~~text
# [Flip the int Boolean](https://edabit.com/challenge/L2vdn63Hwe7geoZQj)
Published by [Someone1](https://edabit.com/user/bi7cvQ3sziZHxhXJa)

conditions language_fundamentals logic validation

An int boolean is same as a normal boolean, just 1 = `true` and 0 = `false`. Make a function that returns an int boolean opposite of an int boolean given (flip the int boolean).

`FlipIntBool(1) ➞ 0`

`FlipIntBool(0) ➞ 1`

### Time Complexity:
The time complexity of `flipIntBool` is _O(1)_, or constant time. The function performs a single subtraction operation (or XOR), which completes in constant time regardless of the input value.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input parameter (`ib`) and the return value (an integer). There is no additional memory allocation that scales with the input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:8Sx3rvu0)

//An int boolean is the same as a normal boolean, just 1 = true and 0 = false.
//Make a function that returns an int boolean opposite of an int boolean given (flip the int boolean).
using BenchmarkDotNet.Attributes;
using System;

namespace Challenges
{
    public class Program30b
    {
        public static int FlipIntBool(int ib) => 1^ib;
    }
    public class BenchmarkProgram30b
    {
        [Benchmark]
        [Arguments(1)]
        [Arguments(0)]
        public int FlipIntBool(int ib) => Program30b.FlipIntBool(ib);
    }
}

using System;
using Challenges.Edabit;
using NUnit.Framework;

namespace Tests
{
    [TestFixture]
    public class Tests30b
    {
        [Test]
        [TestCase(1, 0)]
        [TestCase(0, 1)]
        public void FixedTest(int ib, int expectedResult)
        {
            int result = Program30b.FlipIntBool(ib);
            Assert.That(result, Is.EqualTo(expectedResult));
        }
    }
}
~~~

</details>
