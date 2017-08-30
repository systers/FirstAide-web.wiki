Software Testing is necessary because we all make mistakes. Some of those mistakes are unimportant, but some of them are expensive or dangerous. We need to check everything and anything we produce because things can always go wrong – humans make mistakes all the time. 
Since we assume that our work may have mistakes, hence we all need to check our own work. However some mistakes come from bad assumptions and blind spots, so we might make the same mistakes when we check our own work as we made when we did it. So we may not notice the flaws in what we have done.

For this project, we have included the following testing strategies:
- JavaScript Unit Testing (client-side)
- PHP Unit Testing (server-side)

### Jasmine-Karma: JavaScript Testing 
Jasmine is a behavior-driven development framework for testing JavaScript code. It does not depend on any other JavaScript frameworks. It does not require a DOM. And it has a clean, obvious syntax so that you can easily write tests.

For testing your code against the JavaScript tests run the following command:
```
./node_modules/karma/bin/karma start jasmine.config.js --single-run
```
#### Reference Links to Installation and Getting Started:
- [Getting started with Jasmine](https://jasmine.github.io/pages/getting_started.html)
- [Karma: How it works](https://karma-runner.github.io/1.0/intro/how-it-works.html)

### PHPUnit: PHP Unit Testing
PHPUnit is a programmer-oriented testing framework for PHP. It is an instance of the xUnit architecture for unit testing frameworks. For mocking the object we are using Mockery, which is a simple yet flexible PHP mock object framework for use in unit testing with PHPUnit.

For testing your code against the PHP tests run the following command: 
```
./vendor/bin/phpunit tests/phpUnitTests/
```
#### Reference Links to Installation and Getting Started:
- [Getting Started with PHPUnit](https://phpunit.de/getting-started.html)
- [Mockery: Getting started with mocking objects](http://docs.mockery.io/en/latest/getting_started/index.html)