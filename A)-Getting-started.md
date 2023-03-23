# 1. Demo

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

This command is just a convenient way to copy files into a directory. Check [create-jsenv/demo-web](https://github.com/jsenv/jsenv-core/tree/main/packages/create-jsenv/demo-web/)<sup>↗</sup> to see an example of files constituting a demo.

# 2. File structure 

The following directory structure is recommended. 

```console
project/ -> root directory
  dist/ -> build files will be written here
  scripts/ -> script files goes here
  src/ -> sources files goes here
  package.json
```

Note how source files have a dedicated "src" directory.  
This helps to maintain codebase well structured and configure tools such as ESLint.  
The src and dist directory names are just examples; They can be named differently because their location will be passed via parameters as explained in the next part.

For a simple frontend project, this could result in the following file structure

```console
project/
  dist/
    index.html
  scripts/
    build.mjs
    dev.mjs
  src/
    index.html
  .eslintrc.cjs
  .gitignore
  .prettierrc.yml
  package.json
```

"build.mjs" and "dev.mjs" scripts can be executed directly with node. 

```console
node ./scripts/dev.mjs
```

But in general it's a good practice to alias them in your package.json 

```json
"npm run dev": "node ./scripts/dev.mjs"
```

These scripts are using jsenv JavaScript API documented in the next page.

<table>
 <tr>
  <td width="2000px" align="left" nowrap>
   <a href="Home">< Home</a>
  </td>
  <td width="2000px" align="right" nowrap>
   <a href="B)-JavaScript-API">> B) JavaScript API</a>
  </td>
 </tr>
<table>


