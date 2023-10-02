This page shows how directory and files can be organized while using jsenv. A few key directories and files are introduced like "source files" and "build files".

Jsenv impose zero constraints on your project file structure, you are free to organize files in a different manner.

# 1. Directory structure

```console
project/ -> root directory
  dist/ -> build files will be written here
  scripts/ -> script files goes here
  src/ -> sources files goes here
  package.json
```

# 2. File structure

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

# 3. Scripts

Executable files are inside `scripts/*`. They can be executed directly with node.

```console
node ./scripts/dev.mjs
```

In general it's recommended to run these commands via NPM.  
To achieve this, commands are aliased in _package.json_:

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


