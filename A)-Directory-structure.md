This page helps to discover jsenv but if you prefer to try right away, go to [H) Demos](<H)-Demos>).

# 1. Directory structure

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


