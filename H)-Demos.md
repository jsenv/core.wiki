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


Selecting "web" will copy [create-jsenv/demo-web](https://github.com/jsenv/core/tree/bc7fb0aa2c8ced1db4d7583a2ea1858be464c23b/packages/related/create-jsenv/demo-web)<sup>↗</sup> files into a directory:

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
   <a href="I)-Build-for-Node.js">< I) Build for Node.js</a>
  </td>
  <td width="2000px" align="right" nowrap>
   <a href="K)-Going-further">> K) Going further</a>
  </td>
 </tr>
<table>