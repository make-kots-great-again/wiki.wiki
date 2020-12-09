## Table of contents
 
<table>
  <thead>
    <tr>
      <th><a href="#Test-Environoment-Setup">Test Environoment Setup</a></th>
      <th><a href="#Unit-Tests">Unit Tests</a></th>
      <th><a href="#Integration-Tests">Integration Tests</a></th>
      <th><a href="#End-to-End-Tests">End to End Tests</a></th>
      <th><a href="#Continuous-Integration">C/I Tests</a></th>
   </tr>
  </thead>
</table>


## Test Environoment Setup

Here is some useful commands to setup a test environoment: 

### Useful Commands

- `npm run test:db:setup` - switchs to a test environoment and drops an existing `testing database` then create it & finally runs all migrations.

## Unit Tests
 
### Unit Test Code Coverage 

[![Netlify Status](https://api.netlify.com/api/v1/badges/cb32bd04-e3ab-40a7-8e47-b4fd346c550a/deploy-status)](https://app.netlify.com/sites/unit-test-coverage/deploys)

The code coverage available [here](https://unit-test-coverage.netlify.app/ "unit tests code coverage")

### Unit Test Report

[![Netlify Status](https://api.netlify.com/api/v1/badges/25980231-d3da-470c-bbe4-5079efbef86b/deploy-status)](https://app.netlify.com/sites/unit-tests-report/deploys)

Unit tests report available [here](https://unit-tests-report.netlify.app/ "unit tests report")

### Prerequisites & Tools

Backend `services` and `domain` layers are the prerequisites here.

- **Mocha**

**`npm install mocha --save-dev`**

**Mocha** is a JavaScript test framework that runs in the browser and on Node.js. One of the major features of Mocha is its ability to make asynchronous testing simple and fun, allowing for flexible and accurate reporting.

- **Chai**

**`npm install chai --save-dev`**

**Chai** shines on the freedom of choosing the interface we prefer: **should**, **expect**, **assert** they are all available. We personally used _**should**_ for integration Tests cause it works well with nested objects.

- **Istanbul**

**`npm install --save-dev nyc`**

Istanbul is a great JavaScript test coverage tool that helped us add some coverage to our mocha tests. 

- **Mochawesome**

**`npm install --save-dev mochawesome`**

**Mochawesome** is a custom reporter for use with the Javascript testing framework. All our tests report we made by the Mochawesome library. 


### Run locally with Docker

**Step 1**: Clone this [repository](https://github.com/make-kots-great-again/web "web repo")

**Step 2**: Run `docker-compose up -d` while in the root directory

**Step 3**: Run `npm run cover:unit:nyc` which runs all backend unit tests.

### Useful Commands

- `npm run test:unit` - switchs to a test environoment and then runs all unit tests with no coverage 
- `npm run test:unit:watch` - switchs to a testing environment and then runs all unit tests with no coverage in _`watch`_ mode 
- `npm run cover:unit:nyc` - switchs to a testing environment and then runs all unit tests & uses **Istanbul** as a code coverage reporter
- `npm run cover:unit:mocha` - switchs to a testing environment and then runs all  unit tests & uses **mochawesome** as a custom reporter

## Integration Tests

### Integration Test Code Coverage 

[![Netlify Status](https://api.netlify.com/api/v1/badges/d57ad6ea-fd95-4728-a864-ec373c5b1118/deploy-status)](https://app.netlify.com/sites/integration-test-coverage/deploys)

The code coverage available [here](https://integration-test-coverage.netlify.app/ "integration test coverage")

### Integration Test Report 

[![Netlify Status](https://api.netlify.com/api/v1/badges/67ec06de-a19f-43c0-a44f-e71392c59580/deploy-status)](https://app.netlify.com/sites/integration-tests-report/deploys)

Integration tests report available [here](https://integration-tests-report.netlify.app/ "integration tests report")

### Prerequisites & Tools

Same tools as used in unit tests were used for integration tests.

### Run locally with Docker

**Step 1**: Clone this [repository](https://github.com/make-kots-great-again/web "web repo")

**Step 2**: Run `docker-compose up -d` while in the root directory

**Step 3**: Run `npm run cover:integration:nyc` which runs all backend integration tests.

### Useful Commands

- `npm run test:integration` - switchs to a test environoment and then runs all integration tests with no coverage 
- `npm run test:integration:watch` - switchs to a testing environment and then runs all integration tests with no coverage in _`watch`_ mode 
- `npm run cover:integration:nyc` - switchs to a testing environment and then runs all integration tests & uses **Istanbul** as a code coverage reporter
- `npm run cover:integration:mocha` - switchs to a testing environment and then runs all integration tests & uses **mochawesome** as a custom reporter

## End to End Tests

### Useful Commands

- `npm run test:e2e` - switchs to a testing environment and then runs all e2e tests & uses **mochawesome** as a custom reporter

### E2E Tests Report

[![Netlify Status](https://api.netlify.com/api/v1/badges/5678df6f-cbba-4ad4-b24f-658f617704ad/deploy-status)](https://app.netlify.com/sites/e2e-tests/deploys)

E2E tests report available [here](https://e2e-tests.netlify.app/ "e2e tests")

### Prerequisites & Tools

- **Puppeteer**

**`npm install --save-dev puppeteer`**

**Puppeteer** is a browser automation Node library from the Google Chrome team which enables us to control _programmatically_ Chrome/Chromium and execute common actions much like in a real browser through a decent API. Put simply, it’s a super useful and easy tool for automating, testing and scraping web pages. It runs headless by default, but can be configured to run full non-headless Chrome or Chromium which helps while debugging.

It's important to note that Puppeteer is not a testing tool. It doesn't come with built-in testing assertions, it's just a tool for controlling the browser. But if it's used along with real testing tools such as Mocha & Chai, we get a really interesting framework that allows us to test our app as if it was being used by a user. In another words the combination of Puppeteer, Mocha & Chai helps us test our app from the user's perspective.

- **Example of an E2E Test**

```js
 describe('/POST Login', async () => { 
    
       it('it should login a user', async () => {

            expect(await page.$eval('#formTitle', e => e.innerText))
                .to.eql("Log in to your account");

            expect(await page.$eval('#submitBtn', btn => btn.disabled)).eql(true);

            const pseudo = await page.$('#pseudo'); //
            const password = await page.$('#password');
            const submit = await page.$('#submitBtn');

            await pseudo.click({ clickCount: 3 });
            await pseudo.type('dan500@gmail.com');

            await password.click({ clickCount: 3});
            await password.type('az#azx=3*ùâzH2é01');

            expect(await page.$eval('#submitBtn', btn => btn.disabled)).eql(false);

            await submit.click();
            await page.waitForNavigation();

            expect(page.url()).eql('http://localhost:4200/dashboard');

            const logoutBtn = await page.$('#logoutBtn');
            await logoutBtn.click();
            await page.waitForNavigation();

            expect(page.url()).eql('http://localhost:4200/login');

        });
 }); 
```

## Continuous Integration

Unit & integration tests are also executed during a `push` on the master branch and this within our continuous integration pipeline . If all the tests do not pass, the application is not deployed to production. For more information see [here](https://github.com/make-kots-great-again/wiki/wiki/Server "C/I test info")

