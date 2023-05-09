This page documents how jsenv can be used to write tests.  
Depending where you want to execute tests go to [1. Test for the web](#1-test-for-the-web) or [2. Test for Node.js](#2-test-for-nodejs).

# 1. Test for the web

This section demonstrates how to write a test for _sum.js_:

```js
export const sum = (a, b) => a + b
```

## 1.1 File structure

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

## 1.2 The test file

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

## 1.3 Executing tests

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

## 1.4 Features

## 1.4.1 Executing on more browsers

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

# 2. Test for Node.js

This section demonstrates how to write a test for _sum.mjs_:

```js
export const sum = (a, b) => a + b
```

## 2.1 File structure

_sum.js_ is part of the following file structure:

<pre>
project/
  src/
    <strong>sum.mjs</strong>
  package.json
</pre>

In order to test _sum.mjs_ a few files will be needed, the impacts on the file structure are summarized below:

```diff
project/
+ scripts/
+   test.mjs
  src/
    sum.mjs
+   sum.test.mjs
    index.html 
  package.json
```

## 2.1 The test file

_sum.test.mjs_:

```js
import { sum } from "./sum.mjs"

const actual = sum(1, 2)
const expected = 3
if (actual !== expected) {
  throw new Error(`sum(1,2) should return 3, got ${actual}`)
}
```

## 2.2 Executing test

_scripts/test.mjs_:

```js
import { executeTestPlan, nodeWorkerThread } from "@jsenv/test"

await executeTestPlan({
  rootDirectoryUrl: new URL("../", import.meta.url),
  testPlan: {
    "./src/**/*.test.mjs": {
      node: {
        runtime: nodeWorkerThread(),
      },
    },
  },
})
```

Before executing test, install dependencies with the following command

```console
npm i --save-dev @jsenv/test
```

Everything is ready, test can be executed with the following command:

```console
node ./scripts/test.mjs
```

It will display the following output in the terminal:

```console
✔ execution 1 of 1 completed (all completed)
file: src/sum.test.mjs
runtime: node_worker_thread/16.14.2
duration: 0.08 second

-------------- summary -----------------
1 execution: all completed
total duration: 0.08 second
----------------------------------------
```

## 2.3 Features

### 2.3.1 Configure execution

TODO: 
- [ ] Explain execution can be configured (enable some flags, importmap, etc..)

### 2.3.2 Execute using child process

TODO:
- [ ] Explain that nodeWorkerThread is a bit faster but `nodeChildProcess` can be used too (and have same params)

# 3. Assertion library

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

# 4. JavaScript API

## 4.1 executeTestPlan

The following code illustrates all the parameters of `executeTestPlan`:

```js
import {
  executeTestPlan,
  chromium,
  firefox,
  webkit,
  nodeWorkerThread,
  nodeChildProcess,
} from "@jsenv/test"

const testPlanReport = await executeTestPlan({
  rootDirectoryUrl: new URL("../", import.meta.url),
  testPlan: {
    "./src/**/*.test.html": {
      chromium: {
        runtime: chromium(),
      },
      firefox: {
        runtime: firefox(),
        allocatedMs: 60_000,
      },
      webkit: {
        runtime: webkit(),
        allocatedMs: 40_000,
      },
    },
    "./src/**/*.test.mjs": {
      node_worker: {
        runtime: nodeWorkerThread(),
      },
      node_process: {
        runtime: nodeChildProcess({
          commandLineOptions: ["--no-warnings"],
          env: { TEST: "1" },
          importMap: {
            imports: { foo: "./foo_mock.js" },
          },
        }),
      },
    },
  },
  webServer: {
    origin: "http://localhost:3456",
    rootDirectoryUrl: new URL("../src/", import.meta.url),
    moduleUrl: new URL("./dev.mjs", import.meta.url),
  },
  keepRunning: true,
  logShortForCompletedExecutions: true,
  logMergeForCompletedExecutions: true,
  coverageEnabled: true,
  coverageConfig: {
    "./src/**/*.js": true,
    "./src/**/*.test.mjs": false,
  },
  coverageReportHtml: true,
  coverageReportHtmlDirectoryUrl: new URL("./.coverage/", import.meta.url),
})
```

| Parameter                      | Description                                                                                           |
| ------------------------------ | ----------------------------------------------------------------------------------------------------- |
| rootDirectoryUrl               | Url used to resolve relative urls in other parameters (like testPlan)                                 |
| testPlan                       | Object listing the files to execute and configuring where they will be executed                       |
| keepRunning                    | Boolean that can be used to keep browser/node process alive after all executions are done             |
| logShortForCompletedExecutions | Boolean, when enabled completed execution logs will be shorter                                        |
| logMergeForCompletedExecutions | Boolean, when enabled, as long as executions are completed, logs are overridden to shorten the output |
| coverageEnabled                | Boolean controlling if code coverage will be collected while executing test files                     |
| coverageConfig                 | Object describing the files that should be covered                                                    |
| coverageReportHtml             | Boolean controlling if a code coverage report will be written as HTML files                           |
| coverageReportHtmlDirectoryUrl | String or url where html files composing the code coverage report will be written                     |

### 4.1.1 webServer

| Parameter                  | Description                                                                                                       |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| webServer.origin           | Url listened by the web server                                                                                    |
| webServer.rootDirectoryUrl | Url leading to the root directory for the web server                                                              |
| webServer.moduleUrl        | `executeTestPlan` does a dynamic import on `webServer.moduleUrl` if server is not started at `webServer.origin`   |

### 4.1.2 allocatedMs

Each file is given 30s to execute.
If this duration is exceeded the browser tab (or node process/worker thread) is closed and execution is considered as failed.
This duration can be configured as shown below:

```js
import { executeTestPlan, nodeWorkerThread } from "@jsenv/test"

await executeTestPlan({
  rootDirectoryUrl: new URL("../", import.meta.url),
  testPlan: {
    "./tests/**/*.test.mjs": {
      node: {
        runtime: nodeWorkerThread(),
        allocatedMs: 60_000,
      },
    },
  },
})
```

### 4.1.3 testPlanReport

The value returned by `executeTestPlan` is an object called `testPlanReport`.  
It contains all execution results and a few more infos

## 4.2 Web runtimes

`@jsenv/test` exports the following web runtimes: `chromium`, `firefox` and `webkit`.

```js
import { chromium, firefox, webkit } from "@jsenv/test"
```

They can be configured with the parameters listed below: 

| Parameter               | Description                                                                                                       |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------- |
| headful                 | browser UI would be displayed while running tests                                                                 |
| playwrightLaunchOptions | Will be forwarded to playwright launch, see https://playwright.dev/docs/api/class-browsertype#browser-type-launch |

Each test is executed in a browser tab using one instance of the browser.
It's possible, but a bit slower, to dedicate a browser instance per test using the following runtimes:

```js
import { chromiumIsolatedTab, firefoxIsolatedTab, webkitIsolatedTab } from "@jsenv/test"
``` 

## 4.3 Node.js runtimes

`@jsenv/test` exports the following Node.js runtimes: `nodeWorkerThread` and `nodeChildProcess`.  

```js
import { nodeWOrkerThread, nodeChildProcess } from "@jsenv/test"
```

They can be configured with the parameters listed below: 

| Parameter          | Description                                                                                                             |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| commandLineOptions | Command line options for node, see https://nodejs.org/api/cli.html#options                                              |
| env                | Becomes `process.env`, see "env" in https://nodejs.org/api/child_process.html#child_processexeccommand-options-callback |
| importMap          | Can be used to override import resolution (redirect to other files during test)                                         |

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
 