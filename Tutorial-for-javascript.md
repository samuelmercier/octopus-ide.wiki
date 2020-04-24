# DISCLAIMER

This tutorial was tested on firefox (74) and chromium (81.0.4044.113). I strongly suggest you use either one to test. Feedbacks for any other browsers are more than welcome.

Please note that plugins (AdBlockers) may interfere, and should be disabled.

# Tutorial

This is a simple tutorial allowing you to quickly walk through the possibilities of octopus-ide for the javascript language. It is **NOT** a javascript tutorial.

Open a web browser and go the the url https://samuelmercier.github.io/octopus-ide/

## Browsing a simple Hello World

The IDE by default loads a simple demontrator project. Browse it by expanding the "project" and "scripts" nodes, and click on "hello-world.js". Then run the project by right clicking on the "project" node and selecting "Run".

You should see a new window opening with an alert message (on firefox AdBlock is known to close the window immediately, so you may want to disable it).

The "builtins.js" file contains the semantic material required by the analyzer to compile the project without error. At this stage you may want to try commenting one or two lines (e.g. `@native var alert;`), then save the file (ctrl+s) to trigger a recompilation.

Remember to revert your changes before proceeding to the next section. Alternatively you can reload the page.

## Writing a simple test case

Testing is a central and critical paradigm of modern software development. As such, we will write a simple test to show the possibility of octopus-ide. First, update your simple "hello-world.js" file by introducing a function `buildMessage` that we will put under test:

```
window.onload=function() { alert(buildMessage("World")); };

function buildMessage(input) { return "Hello "+input+"!"; }
```

Then create a new test file by right clicking on the "tests" node and clicking "Create a new test case", type "hello-world-test.js" and click "Create".

Test cases are run by feeding a test function to `Tests.run()`. Paste the following code in your newly created "hello-world-test.js" file:

```
Tests.run(function testHelloWorld() {
    const result=buildMessage("World");

    if(result!=="Hello World!")
        throw new Error("expected Hello World!; got"+result);
});
```

Right click on the "hello-world-test.js" node and click "run".
You should now see that the status of the test (pass) appeared after the name of the node, and if you expand it, you should see the result of the individual test we just wrote.

smr / 2020-04-20
