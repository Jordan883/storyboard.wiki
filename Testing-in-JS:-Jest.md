An important part of our project is going to be to create tests for all of the functions we make. (In fact, we need to make tests ***first*** before developing the features themselves, and be sure to consistently run all of our tests...this is key to Agile development!) In our case, we can attach our tests to our CI checks so that our code is always being checked against expected behavior. To do this, I've added [**jest**](https://jestjs.io/ "Jest homepage") to our package set. Jest is a JS testing framework that lets us easily make tests for our functions and run them in our CI checks.

# How to Use Jest

## File Name: `*.test.js`

Inside of our base project folder, you can see `basicTest.test.js`. ***Any file*** *that follows the format `*.test.js` is a test file that jest will find and run as part of the testing process.* As far as I know, it doesn't matter where the file is in our project: if it follows `*.test.js`, it is a jest test file. (This fact is actually helpful for us...this means that we can place test files throughout our project folders so we can easily access the files inside, and jest will still be able to find the tests.)

## Inside the Test File

Looking back at `basicTest.test.js`, you can see a single basic test case inside. For each test we want to make, we call the function `test([test name], [test function])`, which takes in two parameters. 

- The `test name` is simply a string that describes what the test does. In this case, we're just adding some numbers together.
- The `test function` is what the test actually does in the code. In this file, we've made use of an [arrow function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions 'Arrow Function Documentation') to define what our test should do.

Most of the action of the test occurs in the `test function`. So when we say we're "writing tests", we're really referring to writing out these `test function`s. 

## Test Functions

From my research, Jest tends to be really nice in terms of syntax and readability. In this test, we told jest to ***expect*** **1 + 2** ***to be*** **3**. 