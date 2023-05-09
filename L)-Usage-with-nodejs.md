# 1. Test

This section demonstrates how to write a test for _sum.mjs_:

```js
export const sum = (a, b) => a + b
```

## 1.1 File structure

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

## 1.2 Writing test

_sum.test.mjs_:

```js
import { sum } from "./sum.mjs"

const actual = sum(1, 2)
const expected = 3
if (actual !== expected) {
  throw new Error(`sum(1,2) should return 3, got ${actual}`)
}
```

## 1.3 Executing test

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

## 1.4 Features

### 1.4.1 Configure execution

Execution can be configured as shown below: 

```js
import {
  executeTestPlan,
  nodeWorkerThread,
} from "@jsenv/test"

const testPlanReport = await executeTestPlan({
  rootDirectoryUrl: new URL("../", import.meta.url),
  testPlan: {
    "./src/**/*.test.mjs": {
      node: {
        runtime: nodeWorkerThread({
          commandLineOptions: ["--no-warnings"],
          importMap: {
            imports: { foo: "./foo_mock.js" },
          },
        }),
      },
    },
  },
})
```

The parameters listed below: 

| Parameter          | Description                                                                                                             |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| commandLineOptions | Command line options for node, see https://nodejs.org/api/cli.html#options                                              |
| env                | Becomes `process.env`, see "env" in https://nodejs.org/api/child_process.html#child_processexeccommand-options-callback |
| importMap          | Can be used to override import resolution (redirect to other files during test)                                         |

### 1.4.2 Execute using child process

TODO:
- [ ] Explain that nodeWorkerThread is a bit faster but `nodeChildProcess` can be used too (and have same params)

# 2. Build