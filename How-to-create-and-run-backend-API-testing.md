This page is about how you can set up and run the backend API testing with jest.

### 1. Basic Testing architecture set up
Under the backend/tests folder, you can find the main entry for the backend testing is `main.test.js`. With the modular testing method, the test code is not written here, however, this file serves as a 'collector' of all tests.
![main.test.js](https://i.imgur.com/UwXsm1c.png)

To create a backend test, we need to first create a separate test file. Here I'll use the `menu_item_test.js` as an example.

### 2. Import necessary dependencies
First, we need to import the dependencies required for testing
```
const request = require('supertest');
const server = require('../server');
```
`supertest` is a module we can use to make HTTP requests. And `server` is the target we will make HTTP request to.

### 3. declare and define testing data and necessary methods
Next, we can define the data we want to use during testing, this includes unique users, restaurants, and any necessary information we need to create the test.

![Imgur](https://i.imgur.com/Meejaay.png)

And this is a method used to create a new restaurant owner, log in and require the token

[Imgur](https://i.imgur.com/LvPdT1Z.png)

### 4. define the testing body
Any test will be exposed to the main.test.js, in order to achieve this, we will surrounding the tests with module.exports
```
module.export = ()=>{
    //testing definitions
}
```