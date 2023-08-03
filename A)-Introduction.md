This page contains information that helps to discover jsenv and gives context useful for the rest of the documentation.

If you can't wait to try jsenv, go to [demo page](<https://github.com/jsenv/core/wiki/J)-Demo>)

# 1. Overview

Jsenv is a tool to develop test and build projects using JavaScript. Jsenv is simple, easy to understand and well documented.

Jsenv cares a lot about the developper experience, especially when it comes to tests.

The pillars of jsenv are:

1. A dev server serving source files with autoreload
2. A build generating an optimized version of source files into a directory
3. A build server serving build files
4. A test runner executing test files in web browser(s)

# 2. Why Jsenv

## 2.1 To reduce cognitive load inside test files

When coding, we spend most of our time working on source files. At some point we switch from source files to test files. Suddenly things are different: 
- code does not execute as it would in source files 
- some tools are used differently in test files, some cannot be used at all
- you are forced to code in a certain way that is completely different from the one in source files

This huge gap between source files and test files creates a context switching costing a lot of cognitive energy.  
Jsenv makes a special effort to [provide a solution](<D)-Test>) where switching from source files to test files is easy.

## 2.2 And all this

- A [large browser support during dev](<B)-Dev#21-browser-support>). Because not everyone wants to use latest chrome during dev and it is useful to reproduce bug specific to certain browsers.
- A [large browser support after build](<C)-Build#211-maximal-browser-support>). Because some product still needs to support old versions of Firefox, Chrome and Safari.
- A [single set of files during build](<C)-Build#212-same-build-for-all-browsers>). Because in reality you won't have resources to properly support an other set of files specific to old browsers.
- Versioning during build is robust and [avoids cascading hash changes](https://bundlers.tooling.report/hashing/avoid-cascade/)<sup>↗</sup>
- Ability to [execute tests in multiple browsers](<D)-Test#32-executing-on-more-browsers>): Chrome, Safari, Firefox
- An advanced support of top level await, allowing to use it everywhere
- An advanced support of web workers including worker type module
- Unlock js module features on a regular `<script>` when needed. If you need the behaviour of `<script>` which is to block other `<script>` tag in the page, you'll be happy to still have the power of js modules at your disposal: import to split code in several files and dynamic import to lazy load.

# 3. Directory structure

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


