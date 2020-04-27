# DISCLAIMER

This tutorial was tested on firefox (74) and chromium (81.0.4044.113). I strongly suggest you use either one to test. Feedbacks for any other browsers are more than welcome.

Please note that plugins (AdBlockers) may interfere, and should be disabled.

# Tutorial

This is a simple tutorial allowing you to quickly walk through the possibilities of octopus-ide for the javascript language. It is **NOT** a javascript tutorial.

Open a web browser and go the the url https://samuelmercier.github.io/octopus-ide/

## Browsing a simple Hello World

The IDE by default loads a simple demontrator project. Run it by right clicking on the "project" node and selecting "Run".

You should see a new window opening and displaying an alert message (on firefox AdBlock is known to close the window immediately, so you may want to disable it).

Browse the source code by expanding the "project" and "scripts" nodes, and click on "hello-world.js". This single line file contains the application.

You may also quickly browse the libraries node. It contains two imported libraries:
* octopus/builtins contains the semantic material required to analyze the project, as well as a global constant defining a few functions to handle libraries.
* octopus/testing contains a simple test framework, which we will use shortly. You can already see the syntax to define a library (global object) using the `octopus.define` function.

## Using the console

The console, coupled with the `Error` function/constructor is a powerful debugging tool. To quickly demonstrate this, replace the content of the "hello-world.js" file with the following:
```
window.onload=function() {
	console.log(new Error("Hello World!"));
};
```

Then re-run the project. This time the window will stay blank, but if you go back to the IDE and click on the "Console" tab you should see the error message logged, along with its stack trace.

Revert your changes before proceeding to the next section. Alternatively you can simply reload the page.

## Writing a simple test case

Testing is a central and critical paradigm of modern software development. As such, we will write a simple test to show the possibility of octopus-ide. First, update your simple "hello-world.js" file by introducing a function `buildMessage` that we will put under test:

```
window.onload=function() { alert(buildMessage("World")); };

function buildMessage(input) { return "Hello "+input+"!"; }
```

Then create a new test file by right clicking on the "tests" node and clicking "Create a new test case", type "hello-world-test.js" and click "Create".

Test cases are run by feeding a test function to `octopus/testing.run()`. Paste the following code in your newly created "hello-world-test.js" file:
```
octopus.resolve("octopus/testing").run(function testBuildMessage() {
	const result=buildMessage("World");

	if(result!=="Hello World!")
		throw new Error("expected Hello World!; got "+result);
});
```
As you can see we invoke the `run()` function from the `octopus/testing` library, and make an assertion using an `if/throw` construct.

Right click on the "hello-world-test.js" node and click "run".
You should now see that the status of the test (pass) appeared after the name of the node, and if you expand it, you should see the result of the individual test we just wrote.

To quickly demonstrate a failing test append the following to your `hello-world-test.js` file, then re-run the test:
```
octopus.resolve("octopus/testing").run(function testBuildMessage() {
	throw new Error("this error was expected");
});
```
You should see this time that the test failed, and the error was logged on the console.

## Code coverage

Code coverage can be used to quickly assess which parts of your code are not covered by a test. To quickly demonstrate this, update "hello-world.js" to display a message depending on the time of the day.
```
window.onload=function() {
    alert(buildMessage(new Date(), "World"));
};

function buildMessage(date, input) {
    if(date.getHours()<20)
        return "Hello "+input+"!";
    else
        return "Good evening "+input+"!";
}
```

And update your test accordingly:
```
octopus.resolve("octopus/testing").run(function testBuildMessageDuringDay() {
	const result=buildMessage(new Date("2000-01-01T19:59:59"), "World");

	if(result!=="Hello World!")
		throw new Error("expected Hello World!; got "+result);
});
```
Save your file and run the test in coverage mode by right-clicking on the node and selecting "Run Coverage".

Expand the nodes of the newly opened popup to check the coverage of the individual sources. Lines colored in red were not executed, while those colored in green were. Conditions colored in yellow were only partially evaluated (either the true or false branches, but not both).

As expected, only the daily hours (up to 8pm) were tested.

To increase coverage we will create a second test to cover the evening hours. Create a new file so the tests can be run individually. Close the coverage report and return to the main IDE, then right click on the "tests" node and create a new test. Paste the following content:
```
octopus.resolve("octopus/testing").run(function testBuildMessageDuringDay() {
	const result=buildMessage(new Date("2000-01-01T20:00:00"), "World");

	if(result!=="Good evening World!")
		throw new Error("expected Good evening World!; got "+result);
});
```

Then save your file and run all tests by right-clicking on the "tests" node and selecting "Run all coverage tests".

This time the `buildMessage` function is fully covered.

smr / 2020-04-27
