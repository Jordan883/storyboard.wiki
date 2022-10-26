An important part of our project is going to be to create tests for all of the functions we make. (In fact, we need to make tests ***first*** before developing the features themselves, and be sure to consistently run all of our tests...this is key to Agile development!) In our case, we can attach our tests to our CI checks so that our code is always being checked against expected behavior. To do this, I've added [**jest**](https://jestjs.io/ "Jest homepage") to our package set. Jest is a JS testing framework that lets us easily make tests for our functions and run them in our CI checks.

# File Name: `*.test.js`

Inside of our base project folder, you can see `basicTest.test.js`. ***Any file*** *that follows the format `*.test.js` is a test file that jest will find and run as part of the testing process.* As far as I know, it doesn't matter where the file is in our project: if it follows `*.test.js`, it is a jest test file. (This fact is actually helpful for us...this means that we can place test files throughout our project folders so we can easily access the files inside, and jest will still be able to find the tests.)

# Basic Tests

Looking back at `basicTest.test.js`, you can see a single basic test case inside. For each test we want to make, we call the function `test([test name], [test function])`, which takes in two parameters.

- The `test name` is simply a string that describes what the test does. In this case, we're just adding some numbers together.
- The `test function` is what the test actually does in the code. In this file, we've made use of an [arrow function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions 'Arrow Function Documentation') to define what our test should do.

Most of the action of the test occurs in the `test function`. So when we say we're "writing tests", we're really referring to writing out these functions. 

# Test Functions

From my research, Jest tends to be really nice in terms of syntax and readability. In this test, we told jest to ***expect*** **1 + 2** ***to be*** **3.** So, we used the `expect(value).toBe(value)` syntax. If the two values are the same, the test passes! Otherwise, it fails. (Test passes/failures then bubble up as part of the jest process, and can determine whether the CI check passes or fails.)

## Matchers

In the last example, we compared two values using `toBe()`. (Technically, `expect()` returns something called an *expectation* object, which we then call a *matcher* on, like `toBe()`, in order to resolve the test into a pass or failure.) *Javascript is a tricky language, and `toBe()` will not always work!* `toBe()` uses [`Object.is()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/is 'Object.is() Documentation'), which does an alright job at comparing values, but isn't perfect. 

To compare Objects and Arrays, you need to use `toEqual()`, which moves through an entire object or array structure and compares its values one-by-one to the expected. If you're testing a function that should return a certain object or array, you should use this matcher.

Alongside these, jest has a bunch of other matchers that could be useful when we're writing our tests. You can see a list of some of them [here.](https://jestjs.io/docs/using-matchers 'Matchers Tutorial')

## Asynchronous Code

