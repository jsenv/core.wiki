Introducing jsenv usage in a project: 

- A first part tackles directory structure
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

And runned using NPM:

```console
npm run dev
npm run build
```

☝️ The demos in next part are doing this.

# 2. Demo

The following command can be used to create a jsenv project on a machine.

```console
npm create jsenv@latest
```

This command prompts to choose a demo from a list.
Each demo contains preconfigured scripts:

- `npm run dev`: starts a dev server with autoreload.
- `npm run test`: execute test files on browsers(s) and/or Node.js.
- `npm run build`: generate files optimized for production.

> **Info**
> Executing "npm install" in web demos can take time.
> It is because in these demos tests are runned in headless browsers that needs to be installed first.

The following commands can be used to skip the prompt

| Command                                     |
| ------------------------------------------- |
| `npm create jsenv@latest -- --web`          |
| `npm create jsenv@latest -- --web-preact`   |
| `npm create jsenv@latest -- --web-react`    |
| `npm create jsenv@latest -- --node-package` |

This command is just a convenient way to copy a demo files into a directory. Check [create-jsenv/demo-web](https://github.com/jsenv/core/tree/main/packages/create-jsenv/demo-web/)<sup>↗</sup> to see an example of files constituting a demo.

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


