# 048 Concatenate First and Last Name into One String

Given two strings, firstName and lastName, return a single string in the format "last, first".

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/048%20Concatenate%20First%20and%20Last%20Name%20into%20One%20String.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/048 Concatenate First and Last Name into One String.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Given two strings, firstName and lastName, return a single string in the format "last, first".
function concatName(firstName, lastName) {
    return `${lastName}, ${firstName}`; // Template literal syntax
}
import * as Test from '../testHelper.js';
Test.assertEquals(concatName("John", "Doe"), "Doe, John")
Test.assertEquals(concatName("First", "Last"), "Last, First")
Test.assertEquals(concatName("A", "B"), "B, A")

// In case someone is making odd assumptions about comma characters.
Test.assertEquals(concatName(",", ","), ",, ,")
~~~

## Historical reference notes

<details>
<summary>Cross-language explanation preserved from the study materials</summary>

Reference file: `#042 Concatenate First and Last Name into One String.txt`. These older notes use a separate numbering scheme and may describe C# code, external diagrams or benchmark timings. They are reference material, not measured JavaScript performance. The current implementation and assertions above are authoritative.

~~~text
# [Concatenate First and Last Name into One String](https://edabit.com/challenge/M3mkWXeX4YDun8R2r)
Published by [Pickle](https://edabit.com/user/zzaD2EtTFR7PK52kY)

formatting language_fundamentals strings

Given two strings, `firstName` and `lastName`, return a single string in the format "last, first".

`ConcatName("First", "Last") ➞ "Last, First"`

`ConcatName("John", "Doe") ➞ "Doe, John"`

`ConcatName("Mary", "Jane") ➞ "Jane, Mary"`

Don't forget to `return` the result.

### Time Complexity:
The time complexity of this function is _O(n+m)_. Let 𝑛 be the length of `firstName` and 𝑚 the length of `lastName`.
String concatenation in C# creates a new string, which requires copying the characters from `lastName`, `", "`, and `firstName` into the new string.
Therefore, the time complexity is  _O(n+m)_ as it depends on the length of the input strings.

### Space Complexity:
The time complexity of this function is _O(n+m)_. Only a single integer value is stored, with no additional data structures required.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:fNo047Ay)

//Given two strings, firstName and lastName, return a single string in the format "last, first".
using BenchmarkDotNet.Attributes;
using System;

namespace Challenges
{
    public class Program42
    {
        public static string ConcatName(string firstName, string lastName) => lastName + ", " + firstName;
    }
    public class BenchmarkProgram42
    {
        [Benchmark]
        [Arguments("John", "Doe")]
        [Arguments("First", "Last")]
        [Arguments("A", "B")]
        [Arguments(",", ",")]
        public string ConcatName(string firstName, string lastName) => Program42.ConcatName(firstName, lastName);
    }
}

using System;
using Challenges.Edabit;
using NUnit.Framework;
namespace Tests
{
    [TestFixture]
    public class Tests42
    {
        [Test]
        [TestCase("John", "Doe", "Doe, John")]
        [TestCase("First", "Last", "Last, First")]
        [TestCase("A", "B", "B, A")]
        [TestCase(",", ",", ",, ,")]
        public void FixedTest(string firstName, string lastName, string expectedResult)
        {
            string result = Program42.ConcatName(firstName, lastName);
            Assert.That(result, Is.EqualTo(expectedResult));
        }
    }
}
~~~

</details>
