# 039 Frames Per Second

Create a function that returns the number of frames shown in a given number of minutes for a certain FPS.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/039%20Frames%20Per%20Second%20.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/039 Frames Per Second .js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that returns the number of frames shown in a given number of minutes for a certain FPS.
function frames(minutes, fps) {
    return minutes * fps * 60;
}
import * as Test from '../testHelper.js';
Test.assertEquals(frames(1, 1), 60)
Test.assertEquals(frames(10, 1), 600)
Test.assertEquals(frames(10, 25), 15000)
Test.assertEquals(frames(500, 60), 1800000)
Test.assertEquals(frames(0, 60), 0)
Test.assertEquals(frames(99, 1), 5940)
Test.assertEquals(frames(419, 70), 1759800)
Test.assertEquals(frames(52, 33), 102960)
~~~

## Historical reference notes

<details>
<summary>Cross-language explanation preserved from the study materials</summary>

Reference file: `#032 Frames Per Second.txt`. These older notes use a separate numbering scheme and may describe C# code, external diagrams or benchmark timings. They are reference material, not measured JavaScript performance. The current implementation and assertions above are authoritative.

~~~text
# [Frames Per Second](https://edabit.com/challenge/jX2Hjsk5Xf6T3qdur)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

algorithms language_fundamentals math numbers

Create a function that returns the number of frames shown in a given number of minutes for a certain FPS.

`Frames(1, 1) ➞ 60`

`Frames(10, 1) ➞ 600`

`Frames(10, 25) ➞ 15000`

FPS stands for "frames per second" and it's the number of frames a computer screen shows every second.

### Time Complexity:
The time complexity of `frames` is _O(1)_, or constant time. The function performs a fixed number of multiplications, independent of the input values of `minutes` or `fps`.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input parameters (`minutes` and `fps`) and the return value (an integer). No additional memory is allocated that scales with the input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:N53d3WUa)

//Create a function that returns the number of frames shown in a given number of minutes for a certain FPS.
using BenchmarkDotNet.Attributes;
using System;

namespace Challenges
{
    public class Program32
    {
        public static int Frames(int minutes, int fps) => fps * minutes * 60;
    }
    public class BenchmarkProgram32
    {
        [Benchmark]
        [Arguments(1, 1)]
        [Arguments(10, 1)]
        [Arguments(10, 25)]
        [Arguments(500, 60)]
        [Arguments(0, 60)]
        [Arguments(99, 1)]
        [Arguments(419, 70)]
        [Arguments(52, 33)]
        public int Frames(int minutes, int fps) => Program32.Frames(minutes, fps);
    }
}

using System;
using Challenges.Edabit;
using NUnit.Framework;

namespace Tests
{
    [TestFixture]
    public class Tests32
    {
        [Test]
        [TestCase(1, 1, 60)]
        [TestCase(10, 1, 600)]
        [TestCase(10, 25, 15000)]
        [TestCase(500, 60, 1800000)]
        [TestCase(0, 60, 0)]
        [TestCase(99, 1, 5940)]
        [TestCase(419, 70, 1759800)]
        [TestCase(52, 33, 102960)]
        public void FixedTest(int a, int b, int expectedResult)
        {
            // Arrange
            int minutes = a;
            int fps = b;
            int result = Program32.Frames(minutes, fps);
            Assert.That(result, Is.EqualTo(expectedResult));
        }
    }
}
~~~

</details>
