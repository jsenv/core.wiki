This page documents how jsenv can be used to start a server for source files.  
This server is meant to be used locally, on your machine.  
It reloads the page when a file is saved and provides many other features to help during development.

# 1. How to start dev server

The dev server will be added to a project with the following file structure:

<pre>
project/
  src/
    index.html
  package.json
</pre>

Adding the dev server have the following impacts on that file structure:

```diff
project/
+ scripts/
+    dev.mjs
  src/
    index.html
  package.json
```

_src/index.html_:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Title</title>
    <meta charset="utf-8" />
    <link rel="icon" href="data:," />
  </head>

  <body>
    Hello world
  </body>
</html>
```

_scripts/dev.mjs_:

```js
import { startDevServer } from "@jsenv/core"

await startDevServer({
  sourceDirectoryUrl: new URL("../src/", import.meta.url),
})
```

Before starting dev server, install dependencies with the following command:

```console
npm i --save-dev @jsenv/core
```

Everything is ready, dev server can be started with the following command:

```console
node ./scripts/dev.mjs
```

It will display the following output in the terminal:

```console
✔ start dev server (done in 0.009 second)
- http://localhost:3456
- http://127.0.0.1:3456
```

![Title 2023-05-11 09-10-47](https://github.com/jsenv/core/assets/443639/8af16b6c-7641-4b63-9e15-fbcb42dc59c2)


# 2. Features

## 2.1 sourceMainFilePath

By default the file served at `http://localhost:3456` is `index.html`. It can be configured with `sourceMainFilePath`:

```js
import { startDevServer } from "@jsenv/core";

await startDevServer({
  sourceDirectoryUrl: new URL("../src/", import.meta.url),
  sourceMainFilePath: "./main.html",
});
```

## 2.2 autoreload

When a file is saved jsenv apply changes in all browser connected to the dev server.  
Some changes can be applied without reloading the page, others will reload the page.

TODO: 
- [ ] Explain what is "partial reload" + when it can be used (css for instance)
- [ ] screenshots
- [ ] explain `import.meta.hot` to unlock partial reload on js
- [ ] Explain what is "full reload" + when it is used 
- [ ] screenshots

### 2.2.1 Configure autoreload

By default the following files can trigger a reload:

```js
{
  "**/*": true, // everything inside the source directory
  "**/.*/": false, // except directory starting with a dot
  "**/node_modules/": false, // and except node_modules directory
}
```

The following would change the files being watched:

```js
import { startDevServer } from "@jsenv/core";

await startDevServer({
  sourceDirectoryUrl: new URL("../src/", import.meta.url),
  sourceFilesConfig: {
    "./**/*.js": true,
    "./**/*.css": false,
  }
});
```

### 2.2.2 Disable autoreload

```js
import { startDevServer } from "@jsenv/core";

await startDevServer({
  sourceDirectoryUrl: new URL("../src/", import.meta.url),
  clientAutoreload: false,
});
```

## 2.3 ribbon

By default an orange ribbon is injected into html files. 

![ribbon screenshot](https://user-images.githubusercontent.com/443639/200582214-6506c71b-8557-488b-9572-43a13e549322.png)

It helps to differentiate development from other environments like stage/preprod/prod for instance.

### 2.3.1 Disable ribbon

```js
import { startDevServer } from "@jsenv/core";

await startDevServer({
  sourceDirectoryUrl: new URL("../src/", import.meta.url),
  ribbon: false,
});
```

## 2.4 Error overlay

TODO: 
- [ ] A screenshot of error overlay
- [ ] A link sowing the many examples triggering an error overlay
- [ ] Explain how it is useful (see error without having to open console, click to open in editor, ...)

## 2.5 Node modules

TODO: 
- [ ] Explain that files coming from node modules are like source files except they are versioned (using version in package.json) to be in browser cache -> massive perf boost on second visit

## 2.6 Compatibility with other frameworks

Dev server capabilities can be enhanced using `plugins`.  
The following code would allow to use react and jsx in source files:

```js
import { startDevServer } from "@jsenv/core";
import { jsenvPluginReact } from "@jsenv/plugin-react";

await startDevServer({
  sourceDirectoryUrl: new URL("../src/", import.meta.url),
  plugins: [
    jsenvPluginReact()
  ],
});
```

See the list of plugins in [I) Jsenv plugins](I\)-Jsenv-plugins)

## 2.7 sourcemaps

Dev server generates source mappings and puts a comment into the generated files to let browser remap to original file contents. This behaviour can be configured with `sourcemaps` using one of the following values: 

| Value      | Description                                                                    |
| ---------- | ------------------------------------------------------------------------------ |
| `"inline"` | Generate source mappings and inline them as base64 into a sourcemap comment    |
| `"file"`   | Generate separate files for source mappings with comment pointing on that file |
| `"none"`   | Source mappings are not generated; also disables sourcemap comment injection   |

The default value is `"inline"`

## 2.8 port

The default port listened is `3456`. It can be configured as shown below:

```js
import { startDevServer } from "@jsenv/core";

await startDevServer({
  sourceDirectoryUrl: new URL("../src/", import.meta.url),
  port: 8888,
});
```

## 2.9 https

```js
import { startDevServer } from "@jsenv/core";

await startDevServer({
  sourceDirectoryUrl: new URL("../src/", import.meta.url),
  https: {
    certificate: "-----BEGIN CERTIFICATE-----...-----END CERTIFICATE-----",
    privateKey: "-----BEGIN RSA PRIVATE KEY-----...'-----END RSA PRIVATE KEY-----",
  },
});
```

☝️ The code above does not show the real value for `certificate` and `privateKey`. Usually these value are read from files generated by ssl commands. It's also possible to use [@jsenv/https-local](https://github.com/jsenv/https-local)<sup>↗</sup> to generate certificate and privateKey programmatically.

## 2.10 Browser support

The table below list the browsers supported by jsenv dev server:


| Browser           | Version 
| ----------------- | ---------- 
| Chrome            | 64+        
| Safari            | 11.3+     
| Edge              | 79+        
| Firefox           | 67+        
| Opera             | 51+        
| Safari on IOS     | 12+        
| Samsung Internet  | 9.2+       

☝️ Using an old browser or a browser not listed is possible but browser will likely fail to properly execute the code.

<table>
 <tr>
  <td width="2000px" align="left" nowrap>
   <a href="A)-Getting started">< A) Getting started</a>
  </td>
  <td width="2000px" align="right" nowrap>
   <a href="C)-Build">> C) Build</a>
  </td>
 </tr>
<table>
 