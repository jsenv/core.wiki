This page documents how jsenv can be used to write and execute tests. The tests will be executed in a web browser.
  
If you want to execute tests in Node.js go to [I) Test in Node.js](<I)-Test-in-Node.js>).

Best parts of jsenv tests:

- [Isolated environment](#33-isolated-environment) for each test file
- Each test file is executed like a standard file
  - [debugging a test file === debugging a source file](#14-executing-a-single-test)
  - switching from source files to test files is easy, it saves a lot of energy
- Test files can be executed in [Chrome, Firefox and Safari](#32-execute-on-more-browsers)
- [Execute tests concurrently](#34-execute-tests-concurrently)
 
<!--
When coding, we spend most of our time working on source files. At some point we switch from source files to test files. Suddenly things are different:

- code does not execute as it would in source files
- some tools are used differently in test files, some cannot be used at all
- you are forced to code in a certain way that is completely different from the one in source files

This huge gap between source files and test files creates a context switching costing a lot of cognitive energy.  
-->

# 1. Usage

This section shows how to write a test for a source file and execute it using jsenv.

## 1.1 Project file structure

<pre>
project/
  src/
    <strong>sum.js</strong>
    index.html
  package.json
</pre>

Let's write a test for _sum.js_:

```js
export const sum = (a, b) => a + b;
```

In order to test _sum.js_ a few files will be needed. The impacts on the file structure are summarized below:

```diff
project/
+ scripts/
+   dev.mjs
+   test.mjs
  src/
    sum.js
+   sum.test.html
    index.html
  package.json
```

## 1.2 Writing test

_src/sum.test.html_

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Title</title>
    <meta charset="utf-8" />
    <link rel="icon" href="data:," />
  </head>

  <body>
    <script type="module">
      import { sum } from "./sum.js";

      const actual = sum(1, 2);
      const expected = 3;
      if (actual !== expected) {
        throw new Error(`sum(1,2) should return 3, got ${actual}`);
      }
    </script>
  </body>
</html>
```

## 1.3 Executing tests

_scripts/dev.mjs_: start a web server that is needed to executed _sum.test.html_ in a browser.

```js
import { startDevServer } from "@jsenv/core";

await startDevServer({
  sourceDirectoryUrl: new URL("../src/", import.meta.url),
  port: 3456,
});
```

_scripts/test.mjs_: execute test file(s).

```js
import { executeTestPlan, chromium } from "@jsenv/test";

await executeTestPlan({
  rootDirectoryUrl: new URL("../", import.meta.url),
  testPlan: {
    "./src/**/*.test.html": {
      chromium: {
        runtime: chromium(),
      },
    },
  },
  webServer: {
    origin: "http://localhost:3456",
    rootDirectoryUrl: new URL("../src/", import.meta.url),
    moduleUrl: new URL("./dev.mjs", import.meta.url),
  },
});
```

Before executing test, install dependencies with the following commands

```console
npm i --save-dev @jsenv/core
npm i --save-dev @jsenv/test
npm i --save-dev playwright
```

☝️ [playwright](https://github.com/microsoft/playwright)<sup>↗</sup> is used by `@jsenv/test` to start a web browser.  

Everything is ready, test can be executed with the following command:

```console
node ./scripts/test.mjs
```

It will display the following output in the terminal:

```console
✔ execution 1 of 1 completed (all completed)
file: src/sum.test.html
runtime: chromium/112.0.5615.29
duration: 0.7 second

-------------- summary -----------------
1 execution: all completed
total duration: 0.8 second
----------------------------------------
```

## 1.4 Executing a single test

In a real project there would be many test files:

```
project/
  src/
    sum.test.html
    foo.test.html
    bar.test.html
    ... and so on ...
```

Each test file can be executed in isolation, independently, directly in the browser:

![Title 2023-05-10 14-21-49](https://github.com/jsenv/core/assets/443639/81e27d23-4c82-482b-8124-6e63a9e08dfb)

The page is blank because _sum.test.html_ execution completed without error and without displaying something on the page. Some test could render some UI but it's not the case here.

Debugging test execution can be done using browser dev tools:

![Title 2023-05-10 14-18-33](https://github.com/jsenv/core/assets/443639/6be90afb-9092-452a-87b3-fc9eba240bfd)

# 2. Assertions

To have a basic example, the part of the code comparing `actual` and `expected` was done without an assertion library.  
In pratice a test would likely use one. The diff below shows how the assertion can be written using [@jsenv/assert](https://github.com/jsenv/core/tree/main/packages/independent/assert). Note that any other assertion library would work.

```diff
+ import { assert } from "@jsenv/assert";
import { sum } from "./sum.js";

const actual = sum(1, 2);
const expected = 3;
- if (actual !== expected) {
-   throw new Error(`sum(1,2) should return 3, got ${actual}`);
- }
+ assert({ actual, expected });
```

# 3. Features

## 3.1 Web server autostart

Your web server is automatically started if needed. This is done thanks to the `webServer` parameter.

If there is a server listening at `webServer.origin`:  

1. Tests are executed, using the server already running.

If there is no server listening at `webServer.origin`:

1. `webServer.moduleUrl` or `webServer.command` is executed in a separate process 
2. Code waits for the server to be started, if not started in less than 5s an error is thrown.
3. Test are executed, using the server started in step 1.
4. Once tests are done, server is stopped by killing the process used to start it

## 3.2 Execute on more browsers

```js
import { executeTestPlan, chromium, firefox, webkit } from "@jsenv/test";

await executeTestPlan({
  rootDirectoryUrl: new URL("../", import.meta.url),
  testPlan: {
    "./src/**/*.test.html": {
      chromium: {
        runtime: chromium(),
      },
      firefox: {
        runtime: firefox(),
      },
      webkit: {
        runtime: webkit(),
      },
    },
  },
  webServer: {
    origin: "http://localhost:3456",
    rootDirectoryUrl: new URL("../src/", import.meta.url),
    moduleUrl: new URL("./dev.mjs", import.meta.url),
  },
});
```

The terminal output would be the following:

```console
✔ execution 1 of 3 completed (all completed)
file: src/sum.test.html
runtime: chromium/112.0.5615.29
duration: 0.7 second

✔ execution 2 of 3 completed (all completed)
file: src/sum.test.html
runtime: firefox/111.0
duration: 0.9 second

✔ execution 3 of 3 completed (all completed)
file: src/sum.test.html
runtime: webkit/16.4
duration: 0.4 second

-------------- summary -----------------
3 executions: all completed
total duration: 4.1 seconds
----------------------------------------
```

## 3.3 Isolated environment

Each test is executed in a browser tab using one instance of the browser.  

If you need to push isolation even further you can dedicate a browser instance per test. Use `chromiumIsolatedTab` instead of `chromium`, same for firefox and webkit.

```js
import {
  executeTestPlan,
  chromiumIsolatedTab,
  firefoxIsolatedTab,
  webkitIsolatedTab
} from "@jsenv/test";

await executeTestPlan({
  rootDirectoryUrl: new URL("../", import.meta.url),
  testPlan: {
    "./src/**/*.test.html": {
      chromium: {
        runtime: chromiumIsolatedTab(),
      },
    },
  },
  webServer: {
    origin: "http://localhost:3456",
    rootDirectoryUrl: new URL("../src/", import.meta.url),
    moduleUrl: new URL("./dev.mjs", import.meta.url),
  },
});
``` 

## 3.4 Execute tests concurrently

By default tests are executed sequentially: test waits for the previous one to start. It's possible to execute them concurrently using `concurrency` parameter.

```js
import {
  executeTestPlan,
  chromium,
} from "@jsenv/test";

await executeTestPlan({
  rootDirectoryUrl: new URL("../", import.meta.url),
  concurrency: true,
  testPlan: {
    "./src/**/*.test.html": {
      chromium: {
        runtime: chromium(),
      },
    },
  },
  webServer: {
    origin: "http://localhost:3456",
    rootDirectoryUrl: new URL("../src/", import.meta.url),
    moduleUrl: new URL("./dev.mjs", import.meta.url),
  },
});
```

## 3.5 Allocated time per test

Each file is given 30s to execute.
If this duration is exceeded the browser tab is closed and execution is considered as failed.
This duration can be configured as shown below:

```js
import {
  executeTestPlan,
  chromium,
} from "@jsenv/test";

await executeTestPlan({
  rootDirectoryUrl: new URL("../", import.meta.url),
  testPlan: {
    "./src/**/*.test.html": {
      chromium: {
        runtime: chromium(),
        allocatedMs: 60_000,
      },
    },
  },
  webServer: {
    origin: "http://localhost:3456",
    rootDirectoryUrl: new URL("../src/", import.meta.url),
    moduleUrl: new URL("./dev.mjs", import.meta.url),
  },
});
```

## 3.6 Configuring logs

TODO:
- [ ] Document logShortForCompletedExecutions: true (code example + screenshot)
- [ ] Document logMergeForCompletedExecutions: true (code example + screenshot)

## 3.7 importmap

TODO:
- [ ] Explain that importmap can be used in the HTML file to mock file during test execution

## 3.8 Code coverage

It's possible to collect code coverage while executing tests:

```diff
import { executeTestPlan, chromium, firefox, webkit } from "@jsenv/test";

await executeTestPlan({
  rootDirectoryUrl: new URL("../", import.meta.url),
  testPlan: {
    "./src/**/*.test.html": {
      chromium: {
        runtime: chromium(),
      },
    },
  },
  webServer: {
    origin: "http://localhost:3456",
    rootDirectoryUrl: new URL("../src/", import.meta.url),
    moduleUrl: new URL("./dev.mjs", import.meta.url),
  },
+ coverageEnabled: true,
+ coverageReportJson: true,
+ coverageReportJsonFileUrl: new URL("../.coverage/coverage.json", import.meta.url),
+ coverageReportHtml: true,
+ coverageReportHtmlDirectoryUrl: new URL("../.coverage/", import.meta.url),
});
```

Terminal output after executing tests:

```console
✔ execution 1 of 1 completed (all completed)
file: src/sum.test.html
runtime: chromium/113.0.5672.53
duration: 0.8 second

-------------- summary -----------------
1 execution: all completed
total duration: 1 second
----------------------------------------
-> /Users/d.maillard/dev/jsenv/jsenv-core/docs/demo_test_web_coverage/.coverage/index.html
-> /Users/d.maillard/dev/jsenv/jsenv-core/docs/demo_test_web_coverage/.coverage/coverage.json (1.1 kB)
----------|---------|----------|---------|---------|-------------------
File      | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s 
----------|---------|----------|---------|---------|-------------------
All files |     100 |      100 |     100 |     100 |                   
 sum.js   |     100 |      100 |     100 |     100 |                   
----------|---------|----------|---------|---------|-------------------
```

The HTML coverage can be opened in a browser:

![Code coverage report for sum js 2023-05-11 09-46-17](https://github.com/jsenv/core/assets/443639/4190f398-86e7-4fb9-8c80-c4651d5ef9fd)

When coverage is enabled and tests are runned on multiple browser, you'll encounter the following warning:

```console
Coverage conflict on "./src/file.js", found two coverage that cannot be merged together: v8 and istanbul. The istanbul coverage will be ignored.
--- details ---
This happens when a file is executed on a runtime using v8 coverage (node or chromium) and on runtime using istanbul coverage (firefox or webkit)
--- suggestion ---
disable this warning with coverageV8ConflictWarning: false
--- suggestion 2 ---
force coverage using istanbul with coverageMethodForBrowsers: "istanbul"
```

Consequently code specific to firefox and webkit is considered as not covered:

![image](https://github.com/jsenv/core/assets/443639/82d6f628-b4e0-412a-a1a4-15fda409b0ff)

By default coverages from firefox and webkit are ignored because:
- Chromium coverage is collected using v8
- Firefox and Webkit coverage are collected using istanbul
- v8 coverage and istanbul coverages cannot be merged, see https://github.com/istanbuljs/v8-to-istanbul/issues/144
- v8 coverage is faster and more precise
- coverage from Chromium only is enough

It's still possible to obtain coverage from all browsers by using coverageMethodForBrowsers: "istanbul":

![image](https://github.com/jsenv/core/assets/443639/f797f2f9-c985-4349-be28-9afdf78452be)

## 3.9 Keep browser opened

During test executions browser are opened in headless mode and once all tests are executed all browsers are closed.  
It's possible to display browser and keep them opened using `keepRunning: true`:

```diff
import { executeTestPlan, chromium, firefox, webkit } from "@jsenv/test";

await executeTestPlan({
  rootDirectoryUrl: new URL("../", import.meta.url),
  testPlan: {
    "./src/**/*.test.html": {
      chromium: {
        runtime: chromium(),
      },
    },
  },
  webServer: {
    origin: "http://localhost:3456",
    rootDirectoryUrl: new URL("../src/", import.meta.url),
    moduleUrl: new URL("./dev.mjs", import.meta.url),
  },
+ keepRunning: true,
});
```

In that case execution timeouts are disabled.

## 3.10 Configuring runtime

The following code forwards custom launch options to playwright

```js
import {
  executeTestPlan,
  chromium
} from "@jsenv/test";

await executeTestPlan({
  rootDirectoryUrl: new URL("../", import.meta.url),
  testPlan: {
    "./src/**/*.test.html": {
      chromium: {
        runtime: chromium({
          playwrightLaunchOptions: {
            ignoreDefaultArgs: ["--mute-audio"]
          }
        }),
      },
    },
  },
  webServer: {
    origin: "http://localhost:3456",
    rootDirectoryUrl: new URL("../src/", import.meta.url),
    moduleUrl: new URL("./dev.mjs", import.meta.url),
  },
});
```

See https://playwright.dev/docs/api/class-browsertype#browser-type-launch

# 4. JavaScript API

## 4.1 testPlanResult

The value returned by `executeTestPlan` is an object called `testPlanResult`.  

```js
import { executeTestPlan } from "@jsenv/test";

const testPlanResult = await executeTestPlan();
```

It contains all execution results and a few more infos

<table>
 <tr>
  <td width="2000px" align="left" nowrap>
   <a href="C)-Build">< C) Build</a>
  </td>
  <td width="2000px" align="right" nowrap>
   <a href="E)-Referencing-files">> E) Referencing files</a>
  </td>
 </tr>
<table>
 