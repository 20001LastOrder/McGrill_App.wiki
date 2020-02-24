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

### 4. definition the testing body
Any test will be exposed to the main.test.js as a method, in order to achieve this, we will surrounding the tests with module.exports
```
module.export = ()=>{
    //testing definitions
}
```

Next, we can begin to write the test. Here is an example test
![Imgur](https://i.imgur.com/9zrQLOR.png)

`describe('descript', callback)` function is the actual test function Jest will use to run. It will show the message in the first argument and then call the callback in the second argument. In the callback of describe, we need to define `it('expectation', callback)`. Basically, the expectation is an explanation about what the expected outcome of the test, and the callback defines the actual testing steps.

Let's expect this part a bit more
```
const res = await request(server)
                .post('/menu/item/create?restaurantId='+restaurant_id)
                .set('Authorization',`Bearer ${token}`)
                .set('email', email)
                .send(sample_menu_item);
```
first, request returns a promise, so we put an await there. Then, `post` is the type of the request. After that, we set two headers for the request, the important one is the `Authorization`, this one we will use the token we acquired before when we make the login request. The we send the data with any request body we want to include. 

### 5. Put test to the testing process
After we write the test, we can require it from `main.test.js` so that is will be included in the testing part of the CI.

`const menu_item_test = require('./menu_item_test');`

`menu_item_test();`

### 6. Run the test
Before you make a pull request on the backend feature, make sure that it passes the test you write. If you only want to run your test, you can comment out other tests in `main.test.js` **Make Sure to Change Back Before Push!**

to run the test, type `npm run test` in the backend folder. A sample (passing) output looks like this
![Imgur](https://i.imgur.com/EWyOZzm.png)
 