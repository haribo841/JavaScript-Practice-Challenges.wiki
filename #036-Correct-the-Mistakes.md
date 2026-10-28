# 036 Correct the Mistakes

Fix the code in the code tab to pass this challenge (only syntax errors).

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/036%20Correct%20the%20Mistakes.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/036 Correct the Mistakes.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Fix the code in the code tab to pass this challenge (only syntax errors).
function squared(b) {
	return b * b
}
import * as Test from '../testHelper.js';
Test.assertEquals(squared(10), 100, "Expected 100")
Test.assertEquals(squared(69), 4761, "Expected 4761")
Test.assertEquals(squared(666), 443556, "Expected 443556")
Test.assertEquals(squared(-21), 441, "Expected 441")
Test.assertEquals(squared(21), 441, "Expected 441")
~~~

## Historical reference notes

<details>
<summary>Cross-language explanation preserved from the study materials</summary>

Reference file: `#029 Correct the Mistakes.txt`. These older notes use a separate numbering scheme and may describe C# code, external diagrams or benchmark timings. They are reference material, not measured JavaScript performance. The current implementation and assertions above are authoritative.

~~~text
# [Correct the Mistakes](https://edabit.com/challenge/dWoZAR2iXWqn8ieCa)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

algebra bugs language_fundamentals

Fix the code in the code tab to pass this challenge (only syntax errors). Look at the examples below to get an idea of what the function should do.

`Squared(5) ➞ 25`

`Squared(9) ➞ 81`

`Squared(100) ➞ 10000`

**READ EVERY WORD CAREFULLY, CHARACTER BY CHARACTER!**

Don't overthink this challenge; it's not supposed to be hard.

### Time Complexity:
The time complexity of `squared` is _O(1)_, or constant time. The function performs a single multiplication operation, which completes in constant time regardless of the value of `b`.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input parameter (`b`) and the return value (an integer). No additional memory allocation is required that scales with the input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:zUjYOL0G)

//Look at the examples below to get an idea of what the function should do.
using BenchmarkDotNet.Attributes;
using System;

namespace Challenges
{
    public class Program29b
    {
        public static int Squaed(int b)
        {
            return b * b;
        }
    }
    public class BenchmarkProgram29b
    {
        [Benchmark]
        [Arguments(10)]
        [Arguments(69)]
        [Arguments(666)]
        [Arguments(-21)]
        [Arguments(21)]
        public int Squaed(int b) => Program29b.Squaed(b);
    }
}

using System;
using Challenges.Edabit;
using NUnit.Framework;

namespace Tests
{
    [TestFixture]
    public class Tests29b
    {
        [Test]
        [TestCase(10, 100)]
        [TestCase(69, 4761)]
        [TestCase(666, 443556)]
        [TestCase(-21, 441)]
        [TestCase(21, 441)]
        public void FixedTest(int a, int expectedResult)
        {
            int result = Program29b.Squaed(a);
            Assert.That(result, Is.EqualTo(expectedResult));
        }
    }
}
~~~

</details>
