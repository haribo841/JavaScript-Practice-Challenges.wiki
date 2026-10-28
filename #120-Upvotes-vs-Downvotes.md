# 120 Upvotes vs Downvotes

Given an object containing counts of both upvotes and downvotes, return what vote count should be displayed.

This is calculated by subtracting the number of downvotes from upvotes.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/120%20Upvotes%20vs%20Downvotes.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/120 Upvotes vs Downvotes.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//Given an object containing counts of both upvotes and downvotes, return what vote count should be displayed.
//This is calculated by subtracting the number of downvotes from upvotes.
function getVoteCount(votes) {
    return votes.upvotes - votes.downvotes;
}
import { assertEquals } from '../testHelper.js';
assertEquals(getVoteCount({ upvotes: 13, downvotes: 0 }), 13)
assertEquals(getVoteCount({ upvotes: 2, downvotes: 33 }), -31)
assertEquals(getVoteCount({ upvotes: 132, downvotes: 132 }), 0)
assertEquals(getVoteCount({ upvotes: 0, downvotes: 0 }), 0)
assertEquals(getVoteCount({ downvotes: 4, upvotes: 1 }), -3)
~~~
