# Testing

For testing the backend we are using the following frameworks:

**[Mocha](https://mochajs.org/)**: This is the underlying framework being used to structure and run unit-tests

**[Chai](https://www.chaijs.com/)**: Chai is a BDD / TDD assertion library for Nodejs

**[Supertest](https://github.com/visionmedia/supertest)**: HTTP requests and assertions for testing api calls

**[Sinon](https://sinonjs.org/)**: Standalone test spies, stubs and mocks for JavaScript.

## Setup

from `/code` run: `npm install --save-dev mocha chai supertest sinon`

## Running

from `/code` run: `npm test`

## Example structure for unit test

```
/*
  These will need to be included in every test
*/
const expect = require('chai').expect;
const mongoose = require('mongoose');
const request = require('supertest');
const sinon = require('sinon');
const sandbox = sinon.createSandbox();

/*
  These will be included on a case-by-case basis
*/
const app = require('../app'); // used for supertest
const adminCodes = require('../config/resCodes').admin; // set to whatever resCodes needed
const testVar = require('../config/testVar'); // generic test variables
const Trip = require('../models/trip'); // used when interacting with a mongoose collection

describe('[ description of overall test ]', function() {
  
  describe('[ specific function we are testing ]', function() {

    /*
      before is called at the start of each set of tests to set up the testing environment
    */
    before(function(done) {

      /*
        Create any stubs or variables you need for the tests
      
        example stub:
        var functionStub = sandbox.stub([object to stub], [function to stub])
        functionStub.yields - used to insert values into callback function 
        functionStub.onCall(n).yields - onCall is used to change the behavior of the stub the nth time the functon is called ( see admin.test.js )
        functionStub.withArgs([args]).yields - withArgs is uesed to cahnge the bahvior of the stub when called with specific arguments ( see user.models.test.js )
      */

      done();

    });

    //  Note there is a beforeEach function that is called before each test and not only at the start

    /*
      it - indavidual test
      This is used to test different expected behaviors of a function

      The way our tests are structured there are two types of tests:
        - SUCCESS
        - FAILURE 
      There should be a test created for each of the different ways the function can succeed or fail.
      When there are multiple ways it can succeed or fail add a small desciption in the it name.
    */
    it('name of the test - SUCCESS', function(done){

      /*
        1. any setup that wasn't handled in before or beforeEach
        2. Call functions and record output
        3. check if the output is what you expected
          expect([output]).to.equal([expected output]) - check chai documentation for other asserts
      */

      /*
        For when you are testing an API call you will use supertest
        
        Example:
          request(app)
            .post([url for api call])
            .send([data to be sent in body]) // for get request use .query([query])
            .type('form') // only for post request 
            .end(function(err, res){}) // send api request and calls function with error and result
      */

      done();
    }); 

    it('[name of the test] - [FAULURE error type]', function(done){

      /*
        Same as above but tests when the funciton should fail and how
      */

      done();
    }); 

    it('[name of the test] - [FAULURE error type]', function(done){

      /*
        Same as above but tests when the funciton should fail and how
      */

      done();
    }); 

    /*
      after is called at the end of a set of unit tests to clean up the testing environemnt
    */
    after(function(done) {
      
      /*
        This is where you restore all stubs created and delete any variables that need to be deleted

        If you did create a stub you will need to run:
        sandbox.restore();
      */

      done();

    });

    //  Note there is an afterEach function that is called after each test and not only at the end

  }); 

});

```