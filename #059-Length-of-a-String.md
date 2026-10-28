# 059 Length of a String

Write a function that returns the length of a string.

Make your function recursive.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/059%20Length%20of%20a%20String.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/059 Length of a String.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Write a function that returns the length of a string.
//Make your function recursive.
function length(str) {
    return str === '' ? 0 : 1 + length(str.slice(1));
}
import * as Test from '../testHelper.js';
Test.assertEquals(length('shipment'), 8)
Test.assertEquals(length('apple'), 5)
Test.assertEquals(length('make'), 4)
Test.assertEquals(length('a'), 1)
Test.assertEquals(length(''), 0)
~~~

## Historical reference notes

<details>
<summary>Cross-language explanation preserved from the study materials</summary>

Reference file: `#053 Length of a String.txt`. These older notes use a separate numbering scheme and may describe C# code, external diagrams or benchmark timings. They are reference material, not measured JavaScript performance. The current implementation and assertions above are authoritative.

~~~text
# [Recursion: Length of a String](https://edabit.com/challenge/fqKzsrRhRMWM2TS6C)
Published by [Bjarte](https://edabit.com/user/LLMLqdu88FJrqPENo)

language_fundamentals recursion strings

Write a function that returns the length of a string. **Make your function recursive.**

`Length("apple") ➞ 5`

`Length("make") ➞ 4`

`Length("a") ➞ 1`

`Length("") ➞ 0`

### Time Complexity:
Each call to `Length` makes a recursive call with a string one character shorter than the previous call. Therefore, the function makes 𝑛 recursive calls for a string of length 𝑛. The `Substring` method is _O(n)_, but here it only operates on a single character each time, making the function essentially _O(n)_ due to recursion depth.

### Space Complexity:
Each recursive call adds a new frame to the call stack. For a string of length 𝑛, there will be 𝑛 frames on the stack before reaching the base case, so the space complexity is _O(n)_.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:fwTyihDG)

//Write a function that returns the length of a string.
//Make your function recursive.
using BenchmarkDotNet.Attributes;
using System;
using System.Reflection;
namespace Challenges
{
    public class Program53
    {
        [System.Diagnostics.CodeAnalysis.SuppressMessage("Style", "IDE0057:Use range operator", Justification = "Slower")]
        public static int Length(string str) => string.IsNullOrEmpty(str) ? 0 : 1 + Length(str.Substring(1));
    }
    public class BenchmarkProgram53
    {
        [Benchmark]
        [Arguments("apple")]
        [Arguments("make")]
        [Arguments("a")]
        [Arguments("")]
        public int Length(string str) => Program53.Length(str);
    }
}

using System;
using Challenges.Edabit;
using NUnit.Framework;
namespace Tests
{
    [TestFixture]
    public class Tests53
    {
        [Test]
        [TestCase("apple", 5)]
        [TestCase("make", 4)]
        [TestCase("a", 1)]
        [TestCase("", 0)]
        public void FixedTest(string a, int expectedResult)
        {
            // Arrange
            string word = a;
            int result = Program53.Length(word);
            Assert.That(result, Is.EqualTo(expectedResult));
        }
    }
}
~~~

</details>
