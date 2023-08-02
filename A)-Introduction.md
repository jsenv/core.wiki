Welcome in jsenv documentation for users!

# 1. Overview

Jsenv is a tool to develop test and build projects using JavaScript. It provides:

- a dev server: start a server for source files with autoreload, see [B) Dev](<B)-Dev>)
- a test runner: execute all test files in browsers or Node.js
- a build: generate an optimized version of source files into a directory
- a build server: start a server for build files

Using jsenv for all these tasks leads to a consistent dev experience where switching from a type of task to an other is quick and easy.  
Jsenv promotes standards and does not impose any constraints on your files or the code written inside. This helps your code to be portable to other environment(s).

# 2. Directory structure

This section show the directory and file structure of a project using jsenv.
There is no constraints on the directory and file structure, it's just an example:

_Directory structure_:

```console
project/ -> root directory
  dist/ -> build files will be written here
  scripts/ -> script files goes here
  src/ -> sources files goes here
  package.json
```

_File structure_:

```console
project/
  dist/
    index.html
  scripts/
    build.mjs
    dev.mjs
    test.mjs
  src/
    index.html
  package.json
```


`scripts/*` can be executed directly with node.

```console
node ./scripts/dev.mjs
```

In general it's recommended to run these commands via NPM. To achieve this, commands are aliased in _package.json_:

```json
"scripts": {
  "dev": "node ./scripts/dev.mjs",
  "build": "node ./scripts/build.mjs",
  "test": "node ./scripts/test.mjs"
}
```

Then runned using NPM:

```console
npm run dev
npm run build
npm run test
```

<table>
 <tr>
  <td width="2000px" align="right" nowrap>
   <a href="B)-Dev">> B) Dev</a>
  </td>
 </tr>
<table>


