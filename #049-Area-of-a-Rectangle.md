# 049 Area of a Rectangle

Create a function that calculates the area of a rectangle. If the arguments are invalid, your function must return -1.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/049%20Area%20of%20a%20Rectangle.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/049 Area of a Rectangle.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that calculates the area of a rectangle. If the arguments are invalid, your function must return -1.
function area(h, w) {
    return (h > 0 && w > 0) ? h * w : -1;
}
import * as Test from '../testHelper.js';
Test.assertEquals(area(5, 3), 15)
Test.assertEquals(area(8, 5), 40)
Test.assertEquals(area(5, 4), 20)
Test.assertEquals(area(2, 3), 6)
Test.assertEquals(area(10000, 10000), 100000000)
Test.assertEquals(area(-2, -5), -1)
Test.assertEquals(area(0, 3), -1)
Test.assertEquals(area(5, -3), -1)
Test.assertEquals(area(0, 1), -1)
Test.assertEquals(area(-1, 0), -1)
~~~

## Historical reference notes

<details>
<summary>Cross-language explanation preserved from the study materials</summary>

Reference file: `#043 Area of a Rectangle.txt`. These older notes use a separate numbering scheme and may describe C# code, external diagrams or benchmark timings. They are reference material, not measured JavaScript performance. The current implementation and assertions above are authoritative.

~~~text
# [Area of a Rectangle](https://edabit.com/challenge/Brjw6ZuGjmgE5sEsh)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

algebra geometry math

Create a function that calculates the area of a rectangle. If the arguments are invalid, your function must return `-1`.

`area(3, 4) ➞ 12`

`area(10, 11) ➞ 110`

`area(-1, 5) ➞ -1`

`area(0, 2) ➞ -1`

### Time Complexity:
The time complexity of this function is _O(1)_. This function performs a constant amount of work:
It checks two conditions (`h <= 0` and `w <= 0`), which are _O(1)_.
It performs a multiplication (`h * w`) if the conditions are not met, which is also _O(1)_.

### Space Complexity:
The time complexity of this function is _O(1)_. The function only uses a constant amount of space for storing the parameters and result. No additional space is required that grows with input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:lGUqdluM)

//Create a function that calculates the area of a rectangle.
//If the arguments are invalid, your function must return -1.
using BenchmarkDotNet.Attributes;
using System;
namespace Challenges
{
    public class Program43
    {
        public static int Area(int h, int w) => h <= 0 || w <= 0 ? -1 : h * w;
    }
    public class BenchmarkProgram43
    {
        [Benchmark]
        [Arguments(5, 3)]
        [Arguments(8, 5)]
        [Arguments(5, 4)]
        [Arguments(2, 3)]
        [Arguments(10000, 10000)]
        [Arguments(-2, -5)]
        [Arguments(0, 3)]
        [Arguments(5, -3)]
        [Arguments(0, 1)]
        [Arguments(-1, 0)]
        public int Area(int h, int w) => Program43.Area(h, w);
    }
}

using System;
using Challenges.Edabit;
using NUnit.Framework;
namespace Tests
{
    [TestFixture]
    public class Tests43
    {
        [Test]
        [TestCase(5, 3, 15)]
        [TestCase(8, 5, 40)]
        [TestCase(5, 4, 20)]
        [TestCase(2, 3, 6)]
        [TestCase(10000, 10000, 100000000)]
        [TestCase(-2, -5, -1)]
        [TestCase(0, 3, -1)]
        [TestCase(5, -3, -1)]
        [TestCase(0, 1, -1)]
        [TestCase(-1, 0, -1)]
        public void Area(int h, int w, int expectedResult)
        {
            int result = Program43.Area(h, w);
            Assert.That(result, Is.EqualTo(expectedResult));
        }
    }
}
~~~

</details>
