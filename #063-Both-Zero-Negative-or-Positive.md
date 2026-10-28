# 063 Both Zero, Negative or Positive

Write a function that returns true if both numbers are:

Smaller than 0, OR ...

Greater than 0, OR ...

Exactly 0

Otherwise, return false.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/063%20Both%20Zero%2C%20Negative%20or%20Positive.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/063 Both Zero, Negative or Positive.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Write a function that returns true if both numbers are:
//Smaller than 0, OR ...
//Greater than 0, OR ...
//Exactly 0
//Otherwise, return false.
function both(n1, n2) {
	return (n1 < 0 && n2 < 0) || (n1 > 0 && n2 > 0) || (n1 === 0 && n2 === 0);
}
import { assertEquals } from '../testHelper.js';
[
	[6, 2, true],
	[-6, -9, true],
	[6, -2, false],
	[0, 0, true],
	[100, 1, true],
	[-0, 0, true],
	[-80, -5000, true],
	[6.28, -999, false],
	[-1, 2, false],
	[0, 2, false]
].forEach(x => assertEquals(both(x[0], x[1]), x[2]))
~~~

## Historical reference notes

<details>
<summary>Cross-language explanation preserved from the study materials</summary>

Reference file: `#057 Both Zero, Negative or Positive.txt`. These older notes use a separate numbering scheme and may describe C# code, external diagrams or benchmark timings. They are reference material, not measured JavaScript performance. The current implementation and assertions above are authoritative.

~~~text
# [Both Zero, Negative or Positive](https://edabit.com/challenge/hEWikweXsxQSAgLPX)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

conditions math numbers validation

Write a function that returns `true` if both numbers are:
* Smaller than `0`, OR ...
* Greater than `0`, OR ...
* Exactly `0`

Otherwise, return `false`.

`Both(6, 2) ➞ true`

`Both(0, 0) ➞ true`

`Both(-1, 2) ➞ false`

`Both(0, 2) ➞ false`

Inputs will always be two numbers.

### Time Complexity:
The time complexity is _O(1)_. The function only performs a constant number of operations (three comparisons and two logical `OR` operations), regardless of the values of `n1` and `n2`.

### Space Complexity:
The space complexity is _O(1)_. The function only uses a constant amount of space for storing the input values `n1` and `n2` and does not require additional memory that grows with the input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:BEMKkgA6)

//Write a function that returns true if both numbers are:
//Smaller than 0, OR ...
//Greater than 0, OR ...
//Exactly 0
//Otherwise, return false.
using BenchmarkDotNet.Attributes;
using System;
namespace Challenges
{
    public class Program57
    {
        public static bool Both(int n1, int n2) => n1 < 0 && n2 < 0 || n1 == 0 && n2 == 0 || n1 > 0 && n2 > 0;
    }
    public class BenchmarkProgram57
    {
        [Benchmark]
        [Arguments(6, 2)]
        [Arguments(-6, -9)]
        [Arguments(6, -2)]
        [Arguments(0, 0)]
        [Arguments(100, 1)]
        [Arguments(-0, 0)]
        [Arguments(-80, -5000)]
        [Arguments(6, -999)]
        [Arguments(-1, 2)]
        [Arguments(0, 2)]
        public bool Both(int n1, int n2) => Program57.Both(n1, n2);
    }
}

using System;
using Challenges.Edabit;
using NUnit.Framework;
namespace Tests
{
    [TestFixture]
    public class Tests57
    {
        [Test]
        [TestCase(6, 2, true)]
        [TestCase(-6, -9, true)]
        [TestCase(6, -2, false)]
        [TestCase(0, 0, true)]
        [TestCase(100, 1, true)]
        [TestCase(-0, 0, true)]
        [TestCase(-80, -5000, true)]
        [TestCase(6, -999, false)]
        [TestCase(-1, 2, false)]
        [TestCase(0, 2, false)]
        public void FixedTest(int n, int k, bool expectedResult)
        {
            bool result = Program57.Both(n, k);
            Assert.That(result, Is.EqualTo(expectedResult));
        }
    }
}
~~~

</details>
