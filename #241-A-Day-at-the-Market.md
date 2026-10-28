# 241 A Day at the Market

Backpack Bill and Wallet Will set off for the annual festival.
As they approach the stalls, Bill retorts that he'll be able to bring home more stuff than Will.
Taking this as a challenge, Will refutes and a competition spurs into action.
Backpack Bill has an infinite inventory space, but a limited number of coins.
Wallet Will has an infinite number of coins, but a limited inventory space.
Create a function that returns the name of the man who can bring home the most items.
The parameters are given as follows:
Bill's amount of money.
Will's amount of inventory space.
The item's price.
The item's size.e

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/241%20A%20Day%20at%20the%20Market.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/241 A Day at the Market.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
/*Backpack Bill and Wallet Will set off for the annual festival.
As they approach the stalls, Bill retorts that he'll be able to bring home more stuff than Will.
Taking this as a challenge, Will refutes and a competition spurs into action.
Backpack Bill has an infinite inventory space, but a limited number of coins.
Wallet Will has an infinite number of coins, but a limited inventory space.
Create a function that returns the name of the man who can bring home the most items.
The parameters are given as follows:
Bill's amount of money.
Will's amount of inventory space.
The item's price.
The item's size.e*/
function whoWinsTonight(coins, space, price, size) {
    const billItems = Math.floor(coins / price);
    const willItems = Math.floor(space / size);

    if (billItems > willItems) return 'Bill';
    if (billItems < willItems) return 'Will';
    return 'Tie';
}
import { assertEquals } from '../testHelper.js';
assertEquals(whoWinsTonight(20, 20, 5, 10), 'Bill')
assertEquals(whoWinsTonight(30, 100, 1, 50), 'Bill')
assertEquals(whoWinsTonight(90, 10, 2, 5), 'Bill')

assertEquals(whoWinsTonight(10, 2, 20, 1), 'Will')
assertEquals(whoWinsTonight(40, 100, 5, 10), 'Will')
assertEquals(whoWinsTonight(5, 5, 5, 2), 'Will')

assertEquals(whoWinsTonight(3, 7, 2, 5), 'Tie')
assertEquals(whoWinsTonight(50, 50, 49, 26), 'Tie')
assertEquals(whoWinsTonight(100000, 100000, 1, 1), 'Tie')
~~~
