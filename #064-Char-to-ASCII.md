# 064 Char to ASCII

Create a function that returns the ASCII value of the passed in character.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/064%20Char%20to%20ASCII.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/064 Char to ASCII.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that returns the ASCII value of the passed in character.
function ctoa(c) {
    return c.codePointAt(0);
}
import { assertEquals } from '../testHelper.js';
assertEquals(ctoa(' '), 32)
assertEquals(ctoa('A'), 65)
assertEquals(ctoa(']'), 93)
assertEquals(ctoa('^'), 94)
assertEquals(ctoa('c'), 99)
~~~

## Historical reference notes

<details>
<summary>Cross-language explanation preserved from the study materials</summary>

Reference file: `#058 Char to ASCII.txt`. These older notes use a separate numbering scheme and may describe C# code, external diagrams or benchmark timings. They are reference material, not measured JavaScript performance. The current implementation and assertions above are authoritative.

~~~text
# [Char-to-ASCII](https://edabit.com/challenge/3mFk6gzjcrjN2Hruu)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

algorithms numbers strings

Create a function that returns the ASCII value of the passed in character.

`CharToASCII('S') ➞ 83`

`CharToASCII('m') ➞ 109`

`CharToASCII('1') ➞ 49`

`CharToASCII('a') ➞ 97`

Don't forget to `return` the result.

### Time Complexity:
The time complexity is _O(1)_. Converting a character to its ASCII (or Unicode) integer representation is a constant-time operation and does not depend on the size of any input.

### Space Complexity:
The space complexity is _O(1)_. The function uses a constant amount of space, storing only the input character and returning a single integer value.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:An59Z0Xu)

//Create a function that returns the ASCII value of the passed in character.
using BenchmarkDotNet.Attributes;
using System;
using static System.Net.Mime.MediaTypeNames;

namespace Challenges
{
    public class Program58
    {
        public static int CharToASCII(char ch) => ch;
    }
    public class BenchmarkProgram58
    {
        [Benchmark]
        [Arguments('E')]
        [Arguments('d')]
        [Arguments('a')]
        [Arguments('b')]
        [Arguments('i')]
        [Arguments('t')]
        [Arguments('.')]
        [Arguments(' ')]
        [Arguments('1')]
        public int CharToASCII(char ch) => Program58.CharToASCII(ch);
    }
}

using System;
using Challenges.Edabit;
using NUnit.Framework;
namespace Tests
{
    [TestFixture]
    public class Tests58
    {
        [Test]
        [TestCase('E', 69)]
        [TestCase('d', 100)]
        [TestCase('a', 97)]
        [TestCase('b', 98)]
        [TestCase('i', 105)]
        [TestCase('t', 116)]
        [TestCase('.', 46)]
        [TestCase(' ', 32)]
        [TestCase('1', 49)]
        public void FixedTest(char a, int expectedResult)
        {
            int result = Program58.CharToASCII(a);
            Assert.That(result, Is.EqualTo(expectedResult));
        }
    }
}
~~~

</details>
