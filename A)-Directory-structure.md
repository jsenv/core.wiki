This page shows how directory and files can be organized while using jsenv. A few key directories and files are introduced like "source files" and "build files".

Jsenv impose zero constraints on your project structure, you are free to organize files in a different manner.

```console
project/       -> root directory
  dist/        -> build files will be written here
  scripts/     -> executable files
  src/         -> sources files
  package.json  
```

With a few files it gives the following result:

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

File        | Description                                                                     |  Link to doc
----------- | ------------------------------------------------------------------------------- | -----------
_dev.mjs_   | starts a dev server for files in _src/_                                         | [B) Dev](<B)-Dev>).  
_build.mjs_ | generate an optimized version of files inside _src/_ and write then in _dist/_  | [C) Build](<C)-Build>).  
_test.mjs_  | execute test files                                                              | [D) Test](<D)-Test>)

`scripts/` contains files executable directly with `node` command.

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


