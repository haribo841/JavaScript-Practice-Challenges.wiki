# 057 Broken Bridge

Create a function which validates whether a bridge is safe to walk on (i.e. has no gaps in it to fall through).

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/057%20Broken%20Bridge.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/057 Broken Bridge.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function which validates whether a bridge is safe to walk on (i.e. has no gaps in it to fall through).
function isSafeBridge(str) {
    return !str.includes(" ");
}
import * as Test from '../testHelper.js';
Test.assertEquals(isSafeBridge("####"), true)
Test.assertEquals(isSafeBridge("## ####"), false)
Test.assertEquals(isSafeBridge("#"), true)
Test.assertEquals(isSafeBridge("# #"), false)
~~~

## Historical reference notes

<details>
<summary>Cross-language explanation preserved from the study materials</summary>

Reference file: `#051 Broken Bridge.txt`. These older notes use a separate numbering scheme and may describe C# code, external diagrams or benchmark timings. They are reference material, not measured JavaScript performance. The current implementation and assertions above are authoritative.

~~~text
# [Broken Bridge](https://edabit.com/challenge/CtRJzrY2aPgoqSFAr)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

language_fundamentals strings validation

Create a function which validates whether a bridge is safe to walk on (i.e. has no gaps in it to fall through).

`IsSafeBridge("####") ➞ true`

`IsSafeBridge("## ####") ➞ false`

`IsSafeBridge("#") ➞ true`

You can expect the bridge's ends connecting it to its surrounding.

### Time Complexity:
The time complexity of this function is _O(n)_. The function uses the `Contains` method, which in the worst case, scans each character in `str` to find a space.

### Space Complexity:
The time complexity of this function is _O(1)_. The function uses a constant amount of space for temporary variables and the return value.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:aNjd94Ao)

//Create a function which validates whether a bridge is safe to walk on (i.e. has no gaps in it to fall through).
using BenchmarkDotNet.Attributes;
using System;
namespace Challenges
{
    public class Program51
    {
        public static bool IsSafeBridge(string str)
        {
            foreach (char c in str)
            {
                if (c == ' ') return false;
            }
            return true;
        }
    }
    public class BenchmarkProgram51
    {
        [Benchmark]
        [Arguments("####")]
        [Arguments("## ####")]
        [Arguments("#")]
        [Arguments("# #")]
        public bool IsSafeBridge(string str) => Program51.IsSafeBridge(str);
    }
}

using Challenges.Edabit;
using Microsoft.VisualStudio.TestPlatform.TestHost;
using NUnit.Framework;
namespace Tests
{
    [TestFixture]
    public class Tests51
    {
        [Test]
        [TestCase("####", true)]
        [TestCase("## ####", false)]
        [TestCase("#", true)]
        [TestCase("# #", false)]
        public void FixedTest(string a, bool expectedResult)
        {
            // Arrange
            string bridge = a;
            bool result = Program51.IsSafeBridge(bridge);
            Assert.That(result, Is.EqualTo(expectedResult));
        }
    }
}
~~~

</details>
