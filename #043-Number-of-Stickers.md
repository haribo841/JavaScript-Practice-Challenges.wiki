# 043 Number of Stickers

Given a Rubik's Cube with a side length of n, return the number of individual stickers that are needed to cover the whole cube.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/043%20Number%20of%20Stickers.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/043 Number of Stickers.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Given a Rubik's Cube with a side length of n, return the number of individual stickers that are needed to cover the whole cube.
function howManyStickers(n) {
    return 6 * n * n;
}
import * as Test from '../testHelper.js';
Test.assertEquals(howManyStickers(1), 6)
Test.assertEquals(howManyStickers(2), 24)
Test.assertEquals(howManyStickers(3), 54)
Test.assertEquals(howManyStickers(4), 96)
Test.assertEquals(howManyStickers(5), 150)
Test.assertEquals(howManyStickers(6), 216)
Test.assertEquals(howManyStickers(7), 294)
Test.assertEquals(howManyStickers(8), 384)
Test.assertEquals(howManyStickers(9), 486)
Test.assertEquals(howManyStickers(10), 600)
Test.assertEquals(howManyStickers(11), 726)
Test.assertEquals(howManyStickers(12), 864)
Test.assertEquals(howManyStickers(13), 1014)
Test.assertEquals(howManyStickers(14), 1176)
Test.assertEquals(howManyStickers(15), 1350)
~~~

## Historical reference notes

<details>
<summary>Cross-language explanation preserved from the study materials</summary>

Reference file: `#036 Number of Stickers.txt`. These older notes use a separate numbering scheme and may describe C# code, external diagrams or benchmark timings. They are reference material, not measured JavaScript performance. The current implementation and assertions above are authoritative.

~~~text
# [Number of Stickers](https://edabit.com/challenge/GNf326hy7EDkTmRRu)
Published by [Werdna](https://edabit.com/user/buX4mCQhtXCfBjeno)

algebra math

Given a Rubik's Cube with a side length of `n`, return the number of individual stickers that are needed to cover the whole cube.

* The Rubik's cube of side length `1` has **6 stickers**.
* The Rubik's cube of side length `2` has **24 stickers**.
* The Rubik's cube of side length `3` has **54 stickers**.

`HowManyStickers(1) ➞ 6`

`HowManyStickers(2) ➞ 24`

`HowManyStickers(3) ➞ 54`

Keep in mind there are 6 faces to keep track of.

Expect only positive whole numbers.

### Time Complexity:
The time complexity of `howManyStickers` is _O(1)_, or constant time. The function performs a fixed number of arithmetic operations (multiplication and addition) that do not depend on the input size.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input parameter 𝑛 and the return value (an integer).
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:S2byPMNX)

//Given a Rubik's Cube with a side length of n, return the number of individual stickers that are needed to cover the whole cube.
using BenchmarkDotNet.Attributes;
using System;

namespace Challenges
{
    public class Program36
    {
        public static int HowManyStickers(int n) => 6 * n * n;
    }
    public class BenchmarkProgram36
    {
        [Benchmark]
        [Arguments(1)]
        [Arguments(2)]
        [Arguments(3)]
        [Arguments(4)]
        [Arguments(5)]
        [Arguments(6)]
        [Arguments(7)]
        [Arguments(8)]
        [Arguments(9)]
        [Arguments(10)]
        [Arguments(11)]
        [Arguments(12)]
        [Arguments(13)]
        [Arguments(14)]
        [Arguments(15)]
        public int HowManyStickers(int n) => Program36.HowManyStickers(n);
    }
}

using System;
using Challenges.Edabit;
using NUnit.Framework;

namespace Tests
{
    [TestFixture]
    public class Tests36
    {
        [Test]
        [TestCase(1, 6)]
        [TestCase(2, 24)]
        [TestCase(3, 54)]
        [TestCase(4, 96)]
        [TestCase(5, 150)]
        [TestCase(6, 216)]
        [TestCase(7, 294)]
        [TestCase(8, 384)]
        [TestCase(9, 486)]
        [TestCase(10, 600)]
        [TestCase(11, 726)]
        [TestCase(12, 864)]
        [TestCase(13, 1014)]
        [TestCase(14, 1176)]
        [TestCase(15, 1350)]
        public void FixedTest(int a, int expectedResult)
        {
            // Assert
            int sideLength = a;
            int result = Program36.HowManyStickers(sideLength);
            Assert.That(result, Is.EqualTo(expectedResult));
        }
    }
}
~~~

</details>
