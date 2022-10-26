An important part of our project is going to be to create tests for all of the functions we make. (In fact, we need to make tests ***first*** before developing the features themselves, and be sure to consistently run all of our tests...this is key to Agile development!) In our case, we can attach our tests to our Continuous Integration process so that our code is always being checked against expected behavior. To do this, I've added [**jest**](https://jestjs.io/ "Jest homepage") to our package set. Jest is a JS testing framework that lets us easily make tests for our functions and run them in our CI checks.

# How to Use Jest

Inside of our base project directory, you can see `basicTest.test.js`. ***Any file*** *that follows the format `*.test.js` is a 