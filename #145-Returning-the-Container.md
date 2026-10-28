# 145 Returning the Container

The packaging system is running wild!
The candy is lying loose all over in the warehouse, the cereal is missing, and bread is stuffed in a bottle.
What is going on here? The candy should be in plastic and the bread should be in a bag.
The packaging machine is running the getContainer() function to retrieve the container of a product.
But something is not right...

[Current source and tests](https://github.com/haribo841/JavaScript-Practice-Challenges/blob/master/Edabit/145%20Returning%20the%20Container.js) | [Catalog](Home) | [Testing and tooling](Testing-and-tooling)

## Run this solution

From the cloned repository root, after installing dependencies:

~~~sh
node "Edabit/145 Returning the Container.js"
~~~

Assertions are kept alongside the implementation and throw on failure. A successful run exits with code 0. Run every exercise with `npm test` or both lint and tests with `npm run check`.

## Current implementation and tests

This is the complete executable file, including its imports and inline test cases. Run it from the repository, not as an isolated file copied out of the wiki. Line endings and trailing whitespace are normalized; executable tokens are unchanged.

~~~javascript
/*The packaging system is running wild!
The candy is lying loose all over in the warehouse, the cereal is missing, and bread is stuffed in a bottle.
What is going on here? The candy should be in plastic and the bread should be in a bag.
The packaging machine is running the getContainer() function to retrieve the container of a product.
But something is not right...*/
function getContainer(product) {
	let container
	switch (product) {
		case "Bread":
			container = "bag"
			break
		case "Beer":
			container = "bottle"
			break
		case "Milk":
			container = "bottle"
			break
		case "Cerials":
			container = "box"
			break
		case "Eggs":
			container = "carton"
			break
		case "Candy":
			container = "plastic"
			break
		default:
			container = null
	}

	return container
}
import { assertEquals } from '../testHelper.js';
assertEquals(getContainer("Bread"), "bag")
assertEquals(getContainer("Milk"), "bottle")
assertEquals(getContainer("Beer"), "bottle")
assertEquals(getContainer("Eggs"), "carton")
assertEquals(getContainer("Candy"), "plastic")
assertEquals(getContainer("Cheese"), null)
~~~
