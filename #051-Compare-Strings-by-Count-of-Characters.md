# 051 Compare Strings by Count of Characters

Create a function that takes two strings as arguments and return either true or false depending on whether the

total number of characters in the first string is equal to the total number of characters in the second string.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/051%20Compare%20Strings%20by%20Count%20of%20Characters.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/051 Compare Strings by Count of Characters.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Create a function that takes two strings as arguments and return either true or false depending on whether the
//total number of characters in the first string is equal to the total number of characters in the second string.
function comp(str1, str2) {
    return str1.length === str2.length;
}
import * as Test from '../testHelper.js';
Test.assertEquals(comp("AB", "CD"), true)
Test.assertEquals(comp("ABC", "DE"), false)
Test.assertEquals(comp("hello", "edabit"), false)
Test.assertEquals(comp("meow", "woof"), true)
Test.assertEquals(comp("jrnvjrnnt", "cvjknfjvmfvnfjn"), false)
Test.assertEquals(comp("jkvnjrt", "krnf"), false)
Test.assertEquals(comp("Facebook", "Snapchat"), true)
~~~

## Historical reference notes

<details>
<summary>Cross-language explanation preserved from the study materials</summary>

Reference file: `#045 Compare Strings by Count of Characters.txt`. These older notes use a separate numbering scheme and may describe C# code, external diagrams or benchmark timings. They are reference material, not measured JavaScript performance. The current implementation and assertions above are authoritative.

~~~text
# [Compare Strings by Count of Characters](https://edabit.com/challenge/QEKnEcp9cC6svyaBi)
Published by [supafly](https://edabit.com/user/A9TzwKhGsRfk2D2sk)

conditions strings validation

Create a function that takes two strings as arguments and return either `true` or `false` depending on whether the total number of characters in the first string is equal to the total number of characters in the second string.

`Comp("AB", "CD") ➞ true`

`Comp("ABC", "DE") ➞ false`

`Comp("hello", "edabit") ➞ false`

Don't forget to `return` the result.

### Time Complexity:
The time complexity of this function is _O(1)_. Accessing the Length property of a string in C# is an _O(1)_ operation because the length is precomputed and stored.

### Space Complexity:
The time complexity of this function is _O(1)_. The function does not allocate any additional space that scales with input size; it only needs a constant amount of space for the parameters and return value.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:aKGgjLm8)

//Create a function that takes two strings as arguments and return either true or false depending on whether
//the total number of characters in the first string is equal to the total number of characters in the second string.
using BenchmarkDotNet.Attributes;
using System;

namespace Challenges
{
    public class Program45
    {
        public static bool Comp(string str1, string str2) => str1.Length == str2.Length;
    }
    public class BenchmarkProgram45
    {
        [Benchmark]
        [Arguments("AB", "CD")]
        [Arguments("ABC", "DE")]
        [Arguments("hello", "edabit")]
        [Arguments("meow", "woof")]
        [Arguments("jrnvjrnnt", "cvjknfjvmfvnfjn")]
        [Arguments("jkvnjrt", "krnf")]
        [Arguments("Facebook", "Snapchat")]
        public bool Comp(string str1, string str2) => Program45.Comp(str1, str2);
    }
}

using Challenges.Edabit;
using NUnit.Framework;
using System;
namespace Tests
{
    [TestFixture]
    public class Tests45
    {
        [Test]
        [TestCase("AB", "CD", true)]
        [TestCase("ABC", "DE", false)]
        [TestCase("hello", "edabit", false)]
        [TestCase("meow", "woof", true)]
        [TestCase("jrnvjrnnt", "cvjknfjvmfvnfjn", false)]
        [TestCase("jkvnjrt", "krnf", false)]
        [TestCase("Facebook", "Snapchat", true)]
        public void Comp(string str1, string str2, bool expectedResult)
        {
            bool result = Program45.Comp(str1, str2);
            Assert.That(result, Is.EqualTo(expectedResult));
        }
    }
}
~~~

</details>
