# 033 Maximum Edge of a Triangle

Create a function that finds the maximum range of a triangle's third edge, where the side lengths are all integers.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/033%20Maximum%20Edge%20of%20a%20Triangle.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/033 Maximum Edge of a Triangle.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that finds the maximum range of a triangle's third edge, where the side lengths are all integers.
function nextEdge(side1, side2) {
    return (side1 + side2) - 1;
}
import * as Test from '../testHelper.js';
Test.assertEquals(nextEdge(5, 4), 8)
Test.assertEquals(nextEdge(8, 3), 10)
Test.assertEquals(nextEdge(7, 9), 15)
Test.assertEquals(nextEdge(10, 4), 13)
Test.assertEquals(nextEdge(7, 2), 8)
~~~

## Historical reference notes

<details>
<summary>Cross-language explanation preserved from the study materials</summary>

Reference file: `#026 Maximum Edge of a Triangle.txt`. These older notes use a separate numbering scheme and may describe C# code, external diagrams or benchmark timings. They are reference material, not measured JavaScript performance. The current implementation and assertions above are authoritative.

~~~text
# [Maximum Edge of a Triangle](https://edabit.com/challenge/BFv477kwQm7HDHb6p)
Published by [Robert Halliday](https://edabit.com/user/jAF3wf755tumsRz3P)

algorithms math numbers

Create a function that finds the maximum range of a triangle's third edge, where the side lengths are all integers.

`NextEdge(8, 10) ➞ 17`

`NextEdge(5, 7) ➞ 11`

`NextEdge(9, 2) ➞ 10`

`(side1 + side2) - 1` = maximum range of third edge.

The side lengths of the triangle are positive integers.

Don't forget to `return` the result.

### Time Complexity:
The time complexity of `nextEdge` is _O(1)_, or constant time. The function performs a fixed number of operations (one addition and one subtraction(or decremenation)), regardless of the values of `side1` and `side2`. Thus, the function completes in constant time.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space to store the input parameters (`side1` and `side2`) and the return value (an integer). There is no additional memory allocation that varies with the input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:SITNxE2E)

//Create a function that finds the maximum range of a triangle's third edge, where the side lengths are all integers.
using BenchmarkDotNet.Attributes;
using System;

namespace Challenges
{
    public class Program26b
    {
        public static int NextEdge(int side1, int side2) => --side1 + side2;
    }
    public class BenchmarkProgram26b
    {
        [Benchmark]
        [Arguments(5, 4)]
        [Arguments(8, 3)]
        [Arguments(7, 9)]
        [Arguments(10, 4)]
        [Arguments(7, 2)]
        public int NextEdge(int side1, int side2) => Program26b.NextEdge(side1, side2);
    }
}

using System;
using System.Xml.Linq;
using Challenges.Edabit;
using Microsoft.VisualStudio.TestPlatform.TestHost;
using Newtonsoft.Json.Linq;
using NUnit.Framework;

namespace Tests
{
    [TestFixture]
    public class Tests26b
    {
        [Test]
        [TestCase(5, 4, 8)]
        [TestCase(8, 3, 10)]
        [TestCase(7, 9, 15)]
        [TestCase(10, 4, 13)]
        [TestCase(7, 2, 8)]

        public void FixedTest(int side1, int side2, int expectedResult)
        {
            int result = Program26b.NextEdge(side1, side2);
            Assert.That(result, Is.EqualTo(expectedResult));
        }
    }
}
~~~

</details>
