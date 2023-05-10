This section demonstrates how to write and execute tests with jsenv. The tests will be executed in a web browser.  
If you want to execute tests in Node.js go to [L) Usage with Node.js](L\)-Usage-with-nodejs#1-test).
 
# 1. File structure

Let's write a test for _sum.js_:

```js
export const sum = (a, b) => a + b
```

_sum.js_ is part of the following file structure:

<pre>
project/
  src/
    <strong>sum.js</strong>
    index.html
  package.json
</pre>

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

# 2. Writing test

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
      import { sum } from "./sum.js"

      const actual = sum(1, 2)
      const expected = 3
      if (actual !== expected) {
        throw new Error(`sum(1,2) should return 3, got ${actual}`)
      }
    </script>
  </body>
</html>
```

# 3. Executing tests

_scripts/dev.mjs_: start a web server that is needed to executed _sum.test.html_ in a browser.

```js
import { startDevServer } from "@jsenv/core"

await startDevServer({
  sourceDirectoryUrl: new URL("../src/", import.meta.url),
  port: 3456,
})
```

_scripts/test.mjs_: execute test file(s).

```js
import { executeTestPlan, chromium } from "@jsenv/test"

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
})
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

# 4. Executing a single test

TODO:
- [ ] Explain they can be executed directly in the browser by visiting the page (screenshot required)

# 5. Assertion library

To have a basic example, the part of the code comparing `actual` and `expected` was done without an assertion library.  
In pratice a test would likely use one. The diff below shows how the assertion can be written using [@jsenv/assert](../assert). Note that any other assertion library would work.

```diff
+ import { assert } from "@jsenv/assert"
import { sum } from "./sum.js"

const actual = sum(1, 2)
const expected = 3
- if (actual !== expected) {
-   throw new Error(`sum(1,2) should return 3, got ${actual}`)
- }
+ assert({ actual, expected })
```

# 6. Features

## 6.1 web server autostart

TODO
- [ ] Explain that executeTestPlan check if `webServer.origin` is listened and, if not, does a dynamic import on `webServer.moduleUrl`
- [ ] A word to say that any standard web server can be used

## 6.2 Executing on more browsers

```js
import { executeTestPlan, chromium, firefox, webkit } from "@jsenv/test"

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
})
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

## 6.3 Allocated time

Each file is given 30s to execute.
If this duration is exceeded the browser tab is closed and execution is considered as failed.
This duration can be configured as shown below:

```js
import {
  executeTestPlan,
  chromium,
} from "@jsenv/test"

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
})
```

## 6.4 Configuring logs

TODO:
- [ ] Document logShortForCompletedExecutions: true (code example + screenshot)
- [ ] Document logMergeForCompletedExecutions: true (code example + screenshot)

## 6.5 importmap

TODO:
- [ ] Explain that importmap can be used in the HTML file to mock file during test execution

## 6.6 Code coverage

TODO: 
- [ ] Show how code coverage can be collected (code example + terminal output)
- [ ] Show how to generate html report (code + screenshot: celui de coverage_istanbul/)
- [ ] Show how to generate json report (code + terminal output)

## 6.7 Isolated tab

Each test is executed in a browser tab using one instance of the browser.
It's possible, but a bit slower, to dedicate a browser instance per test using the following runtimes:

```js
import { chromiumIsolatedTab, firefoxIsolatedTab, webkitIsolatedTab } from "@jsenv/test"
``` 

## 6.8 Keep browser opened

TODO:
- [ ] Document keepRunning: true who would display browser UI + keep them alive after test execution (useful for debug)

## 6.9 Configuring execution

The following code forwards custom launch options to playwright

```js
import {
  executeTestPlan,
  chromium
} from "@jsenv/test"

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
})
```

See https://playwright.dev/docs/api/class-browsertype#browser-type-launch

# 7. JavaScript API

## 7.1 testPlanReport

The value returned by `executeTestPlan` is an object called `testPlanReport`.  

```js
import { executeTestPlan } from "@jsenv/test"

const testPlanReport = await executeTestPlan()
```

It contains all execution results and a few more infos

<table>
 <tr>
  <td width="2000px" align="left" nowrap>
   <a href="C)-Build">< C) Build</a>
  </td>
  <td width="2000px" align="right" nowrap>
   <a href="E)-Browser-support">> E) Browser support</a>
  </td>
 </tr>
<table>
 