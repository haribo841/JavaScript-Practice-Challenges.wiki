# 056 Number Even or Odd

Create a function that takes a number as an argument and returns "even" for even numbers and "odd" for odd numbers.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/056%20Number%20Even%20or%20Odd.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/056 Number Even or Odd.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes a number as an argument and returns "even" for even numbers and "odd" for odd numbers.
function isEvenOrOdd(num) {
    return num % 2 === 0 ? "even" : "odd";
}
import * as Test from '../testHelper.js';
Test.assertEquals(isEvenOrOdd(3), "odd")
Test.assertEquals(isEvenOrOdd(0), "even")
Test.assertEquals(isEvenOrOdd(7), "odd")
Test.assertEquals(isEvenOrOdd(12), "even")
Test.assertEquals(isEvenOrOdd(6474), "even")
Test.assertEquals(isEvenOrOdd(563), "odd")
Test.assertEquals(isEvenOrOdd(3), "odd")
Test.assertEquals(isEvenOrOdd(1111100000), "even")
Test.assertEquals(isEvenOrOdd(301), "odd")
Test.assertEquals(isEvenOrOdd(-3), "odd")
Test.assertEquals(isEvenOrOdd(-0), "even")
Test.assertEquals(isEvenOrOdd(-7), "odd")
Test.assertEquals(isEvenOrOdd(-12), "even")
Test.assertEquals(isEvenOrOdd(-6474), "even")
Test.assertEquals(isEvenOrOdd(-563), "odd")
Test.assertEquals(isEvenOrOdd(-3), "odd")
Test.assertEquals(isEvenOrOdd(-1111100000), "even")
Test.assertEquals(isEvenOrOdd(-301), "odd")
~~~

## Historical reference notes

<details>
<summary>Cross-language explanation preserved from the study materials</summary>

Reference file: `#050 Number Even or Odd.txt`. These older notes use a separate numbering scheme and may describe C# code, external diagrams or benchmark timings. They are reference material, not measured JavaScript performance. The current implementation and assertions above are authoritative.

~~~text
# [Is the Number Even or Odd?](https://edabit.com/challenge/kDiiPsskTgBTHxG43)
Published by [Николай](https://edabit.com/user/5ANQoBhhGDbnZ4rAQ)

conditions math numbers validation

Create a function that takes a number as an argument and returns `"even"` for even numbers and `"odd"` for odd numbers.

`isEvenOrOdd(3) ➞ "odd"`

`isEvenOrOdd(146) ➞ "even"`

`isEvenOrOdd(19) ➞ "odd"`

Dont forget to `return` the result.

Input will always be a valid integer.

Expect negative integers (whole numbers).

Tests are case sensitive (return `"even"` or `"odd"` in lowercase).

### Time Complexity:
The time complexity of this function is _O(1)_. The function performs a constant number of operations (modulus operation and conditional check).

### Space Complexity:
The time complexity of this function is _O(1)_. The function uses a constant amount of space for the parameter `num` and the return value (`"even"` or `"odd"`), regardless of the input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:HJae8GrZ)

//Create a function that takes a number as an argument and returns "even" for even numbers and"odd" for odd numbers.
using Benchmark;
using BenchmarkDotNet.Attributes;
using System;
namespace Challenges
{
    public class Program50
    {
        public static string IsEvenOrOdd(int num) => num % 2 == 0 ? "even" : "odd";
    }
    public class BenchmarkProgram50
    {
        [Benchmark]
        [Arguments(3)]
        [Arguments(0)]
        [Arguments(7)]
        [Arguments(12)]
        [Arguments(6474)]
        [Arguments(563)]
        [Arguments(3)]
        [Arguments(301)]
        [Arguments(-3)]
        [Arguments(-0)]
        [Arguments(-7)]
        [Arguments(-12)]
        [Arguments(-563)]
        [Arguments(-6474)]
        [Arguments(-3)]
        [Arguments(-301)]
        public string IsEvenOrOdd(int num) => Program50.IsEvenOrOdd(num);
    }
}

using Challenges.Edabit;
using NUnit.Framework;
namespace Tests
{
    [TestFixture]
    public class Tests50
    {
        [Test]
        [TestCase(3, "odd")]
        [TestCase(0, "even")]
        [TestCase(7, "odd")]
        [TestCase(12, "even")]
        [TestCase(6474, "even")]
        [TestCase(563, "odd")]
        [TestCase(3, "odd")]
        [TestCase(301, "odd")]
        [TestCase(-3, "odd")]
        [TestCase(-0, "even")]
        [TestCase(-7, "odd")]
        [TestCase(-12, "even")]
        [TestCase(-563, "odd")]
        [TestCase(-6474, "even")]
        [TestCase(-3, "odd")]
        [TestCase(-301, "odd")]
        public void FixedTest(int num, string expectedResult)
        {
            // Arrange
            int number = num;
            string result = Program50.IsEvenOrOdd(number);
            Assert.That(result, Is.EqualTo(expectedResult));
        }
    }
}
~~~

</details>
