# 239 Returning Valid Units of Measure

There has been a masterdata issue which affected the unit of measure of the products.

All values need to be checked if they are valid.

The unit of measure is valid when it is either "L"(liters), "PCE"(pieces) OR when the product has a comment.

The return value should be a Boolean.

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/239%20Returning%20Valid%20Units%20of%20Measure.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/239 Returning Valid Units of Measure.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
//There has been a masterdata issue which affected the unit of measure of the products.
//All values need to be checked if they are valid.
//The unit of measure is valid when it is either "L"(liters), "PCE"(pieces) OR when the product has a comment.
//The return value should be a Boolean.
function hasValidUnitOfMeasure(product = {}) {
	const { unitOfMeasure, comment } = product
	return (Boolean(comment) || unitOfMeasure === 'L' || unitOfMeasure === 'PCE')
}
import { assertEquals } from '../testHelper.js';
assertEquals(hasValidUnitOfMeasure({ "product": "Milk", unitOfMeasure: "L" }), true)
assertEquals(hasValidUnitOfMeasure({ "product": "Cheese", unitOfMeasure: "PCE" }), true)
assertEquals(hasValidUnitOfMeasure({ "product": "Eggs", comment: "Eggs are too different in size" }), true)
assertEquals(hasValidUnitOfMeasure({ "product": "Cerials", unitOfMeasure: "" }), false)
assertEquals(hasValidUnitOfMeasure({ "product": "Flour" }), false)
assertEquals(hasValidUnitOfMeasure({ "product": "Beer", unitOfMeasure: false }), false)
assertEquals(hasValidUnitOfMeasure({ "product": "Beef", unitOfMeasure: "Cow" }), false)
assertEquals(hasValidUnitOfMeasure(), false)
~~~
