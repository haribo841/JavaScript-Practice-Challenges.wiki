# 054 Drinks Allowed

A bartender is writing a simple program to determine whether he should serve drinks to someone.

He only serves drinks to people 18 and older and when he's not on break.

Given the person's age, and whether break time is in session, create a function which returns whether he should serve drinks.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/054%20Drinks%20Allowed.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/054 Drinks Allowed.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//A bartender is writing a simple program to determine whether he should serve drinks to someone.
//He only serves drinks to people 18 and older and when he's not on break.
//Given the person's age, and whether break time is in session, create a function which returns whether he should serve drinks.
function shouldServeDrinks(age, onBreak) {
    return age >= 18 && !onBreak;
}
import * as Test from '../testHelper.js';
Test.assertEquals(shouldServeDrinks(17, true), false)
Test.assertEquals(shouldServeDrinks(30, true), false)
Test.assertEquals(shouldServeDrinks(24, false), true)
Test.assertEquals(shouldServeDrinks(18, false), true)
Test.assertEquals(shouldServeDrinks(3, false), false)
~~~

## Historical reference notes

<details>
<summary>Cross-language explanation preserved from the study materials</summary>

Reference file: `#048 Drinks Allowed.txt`. These older notes use a separate numbering scheme and may describe C# code, external diagrams or benchmark timings. They are reference material, not measured JavaScript performance. The current implementation and assertions above are authoritative.

~~~text
# [Drinks Allowed?](https://edabit.com/challenge/bzsF34gPLKKD7q7wi)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

conditions language_fundamentals logic validation

A bartender is writing a simple program to determine whether he should serve drinks to someone. He only serves drinks to people **18 and older** and when **he's not on break**.

Given the person's age, and whether break time is in session, create a function which returns whether he should serve drinks.

`ShouldServeDrinks(17, true) ➞ false`

`ShouldServeDrinks(19, false) ➞ true`

`ShouldServeDrinks(30, true) ➞ false`

Return `true` or `false`.

Some countries have a slightly higher drinking age, but for the purposes of this challenge, it will be **18**.

### Time Complexity:
The time complexity of this function is _O(1)_. The function performs a constant number of operations (comparison and logical AND).

### Space Complexity:
The time complexity of this function is _O(1)_. The function only uses a constant amount of space for the parameters `age` and `on_break` and the return value.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:mbz75mx4)

//A bartender is writing a simple program to determine whether he should serve drinks to someone.
//He only serves drinks to people 18 and older and when he's not on break.
//Given the person's age, and whether break time is in session, create a function which returns whether he should serve drinks.
using BenchmarkDotNet.Attributes;
using System;
namespace Challenges
{
    public class Program48
    {
            public static bool ShouldServeDrinks(int age, bool on_break) => !on_break && age >= 18;
    }
    public class BenchmarkProgram48
    {
        [Benchmark]
        [Arguments(17, true)]
        [Arguments(30, true)]
        [Arguments(24, false)]
        [Arguments(18, false)]
        [Arguments(16, false)]
        [Arguments(18, true)]
        [Arguments(17, false)]
        public bool ShouldServeDrinks(int age, bool on_break) => Program48.ShouldServeDrinks(age, on_break);
    }
}

using Challenges.Edabit;
using NUnit.Framework;
namespace Tests
{
    [TestFixture]
    public class Tests48
    {
        [Test]
        [TestCase(17, true, false)]
        [TestCase(30, true, false)]
        [TestCase(24, false, true)]
        [TestCase(18, false, true)]
        [TestCase(16, false, false)]
        [TestCase(18, true, false)]
        [TestCase(17, false, false)]
        public void FixedTest(int a, bool b, bool expectedResult)
        {
            // Arrange
            int age = a;
            bool on_break = b;
            bool result = Program48.ShouldServeDrinks(age, on_break);
            Assert.That(result, Is.EqualTo(expectedResult));
        }
    }
}
~~~

</details>
