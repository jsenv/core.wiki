This page contains information that helps to discover jsenv and gives context for the rest of the documentation.

# 1. Overview

Jsenv is a tool to develop test and build projects using JavaScript. This tool makes a special effort to let you free to organize as you want. Jsenv is simple, easy to understand and well documented.

Jsenv cares a lot about the developper experience, especially when it comes to tests.

The pillars of jsenv are:

1. A dev server serving source files with autoreload
2. A build generating an optimized version of source files into a directory
3. A build server serving build files
4. A test runner executing test files in web browser(s)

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


