Introducing jsenv usage in a project: 

- The first part tackles directory structure
- The second one contains demos that can be used to try jsenv in different projects

# 1. Directory structure 

The following directory structure is recommended:

```console
project/ -> root directory
  dist/ -> build files will be written here
  scripts/ -> script files goes here
  src/ -> sources files goes here
  package.json
```

This is just a recommendation, jsenv can be used on other directory structures.

A typical web project would have at least the following files:

```console
project/
  dist/
    index.html
  scripts/
    build.mjs
    dev.mjs
  src/
    index.html
  package.json
```

"build.mjs" and "dev.mjs" scripts can be executed directly with node. 

```console
node ./scripts/dev.mjs
```

In general it's recommended to run these commands via NPM though. To achieve this, commands can be aliased in _package.json_:

```json
"scripts": {
  "dev": "node ./scripts/dev.mjs",
  "build": "node ./scripts/build.mjs"
}
```

Then runned using NPM:

```console
npm run dev
npm run build
```

☝️ The demo part below will use NPM to run commands.

# 2. Demo

A demo is a project pre-configured with jsenv.

The following command can be used to install and try a demo:

```console
npm create jsenv@latest
```

It will prompt to choose one of the available demo:

```console
? Select a demo: › - Use arrow-keys. Return to submit.
❯   web
    web-react
    web-preact
    node-package
```


Selecting "web" will copy [create-jsenv/demo-web](https://github.com/jsenv/core/tree/main/packages/create-jsenv/demo-web/)<sup>↗</sup> files into a directory:

```console
✔ Select a demo: › web
✔ copy demo files into "[...]jsenv-demo-web/" (done in 0.1 second)
----- commands to run -----
cd jsenv-demo-web
npm install
npm start
---------------------------
```

After running the suggested commands the demo is ready.

> **Info**
> "npm install" can take time because tests are runned in headless browsers that needs to be installed first.

The demo contains preconfigured scripts:

- `npm run dev`: starts a server for source files; Documented in [B) Dev](./B\)-Dev).
- `npm run build`: generate files optimized for production; Documented in [C) Build](./C\)-Build).
- `npm run build:serve`: start a server for build files; Documented in [C) Build#how-to-serve-build-files](./C\)-Build#3-how-to-serve-build-files).
- `npm run test`: execute test files on browsers(s); Documented in [D) Test](./D\)-Test).

<!--
The following commands can be used to skip the prompt

| Command                                     |
| ------------------------------------------- |
| `npm create jsenv@latest -- --web`          |
| `npm create jsenv@latest -- --web-preact`   |
| `npm create jsenv@latest -- --web-react`    |
| `npm create jsenv@latest -- --node-package` |
-->

<table>
 <tr>
  <td width="2000px" align="left" nowrap>
   <a href="Home">< Home</a>
  </td>
  <td width="2000px" align="right" nowrap>
   <a href="B)-Dev">> B) Dev</a>
  </td>
 </tr>
<table>


