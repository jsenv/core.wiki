Official plugins written and maintained by jsenv.

- [1. jsenvPluginBundling](#1-jsenvPluginBundling)
- [2. jsenvPluginMinification](#2-jsenvPluginMinification)
- [3. jsenvPluginGlobals](#3-jsenvPluginGlobals)
- [4. jsenvPluginPlaceholders](#4-jsenvPluginPlaceholders)
- [5. jsenvPluginCommonJs](#5-jsenvPluginCommonJs)
- [6. jsenvPluginToolbar](#6-jsenvPluginToolbar)
- [7. jsenvPluginPreact](#7-jsenvPluginPreact)
- [8. jsenvPluginReact](#8-jsenvPluginReact)

A plugin is meant to be used either:
- during dev
- during build
- during dev and build

If a plugin meant to apply during dev is passed to the build function it will be ignored. Same for a plugin meant to apply during build passed to the dev server.<br />
When a plugin is meant to apply both during dev and build, it must be passed to both [startDevServer](B\)-JavaScript-API#1-startDevServer) and [build](B\)-JavaScript-API#2-build). 

# 1. jsenvPluginBundling

**applies**: only during build.

Bundling drastically reduces the number of files after build by concatenating file contents.
This plugin enables bundling on the following file types:

| File type | bundler used under the hood                                                |
| --------- | -------------------------------------------------------------------------- |
| js module | [rollup](https://github.com/rollup/rollup)<sup>↗</sup>                     |
| css       | [lightningcss](https://github.com/parcel-bundler/lightningcss)<sup>↗</sup> |

```console
npm i --save-dev @jsenv/plugin-bundling
```

```js
import { build } from "@jsenv/core"
import { jsenvPluginBundling } from "@jsenv/plugin-bundling"

const buildResult = await build({
  rootDirectoryUrl: new URL("./", import.meta.url),
  buildDirectoryUrl: new URL("./dist/", import.meta.url),
  entryPoints: {
    "./src/main.html": "main.html"
  },
  plugins: [
    jsenvPluginBundling()
  ],
})
```

Use an object to configure what is bundled:

```js
jsenvPluginBundling({
  js_module: false,
  css: true
})
```

## 1.1 Js module chunks

Build decides the number and the content of files that will be written to the build directory. It's possible to force the content of some js module files to go into specific files using `chunks`.
The code below puts content of node modules and `src/a.js` into `vendors.js`

```js
jsenvPluginBundling({
  js_module: {
    chunks: {
      vendors: {
        "**/node_modules/": true,
        "src/a.js": true
      },
    }
  },
})
```

Code found in js module files will be put into a single js module file.
Dynamic imports are preserved, so that 
When js module contains a dynamic import a new file is created to preserve code splitting.
And each dynamic import will create an additional file.
It's possible to force a subset of files to be put into a dedicated file.

# 2. jsenvPluginMinification

**applies**: only during build.

Minification decreases file size.
This plugin enables minification during build on the following file types:

| File type                | Minifier used under the hood                                               |
| ------------------------ | -------------------------------------------------------------------------- |
| js module and js classic | [terser](https://github.com/terser/terser)<sup>↗</sup>                     |
| html and svg             | [html-minifier](https://github.com/kangax/html-minifier)<sup>↗</sup>       |
| css                      | [lightningcss](https://github.com/parcel-bundler/lightningcss)<sup>↗</sup> |
| json                     | White spaces are removed using JSON.stringify                              |

```console
npm i --save-dev @jsenv/plugin-minification
```

```js
import { build } from "@jsenv/core"
import { jsenvPluginMinification } from "@jsenv/plugin-minification"

const buildResult = await build({
  rootDirectoryUrl: new URL("./", import.meta.url),
  buildDirectoryUrl: new URL("./dist/", import.meta.url),
  entryPoints: {
    "./src/main.html": "main.html"
  },
  plugins: [
    jsenvPluginMinification()
  ],
})
```

Use an object to configure what is minified:

```js
jsenvPluginMinification({
  html: false,
  css: true,
  js_classic: true,
  js_module: true,
  json: false,
  svg: false,
})
```

# 3. jsenvPluginGlobals

**applies**: during dev and build.

Inject JS globals into HTML or JS file contents.

```console
npm i --save-dev @jsenv/plugin-globals
```

```js
import { startDevServer } from "@jsenv/core"
import { jsenvPluginGlobals } from "@jsenv/plugin-globals"

startDevServer({
  rootDirectoryUrl: new URL("./", import.meta.url),
  plugins: [
    jsenvPluginInjectGlobals({
      "./main.js": (urlInfo, context) => {
        return { __ENV__: context.dev ? "dev" : "build" }
      },
    }),
  ],
})
```

Assuming `"main.js"` content is the following:

```js
console.log(window.__ENV__)
```

The plugin would transform file content as follows:

```diff
+ window.__ENV__ = "dev"
console.log(window.__ENV__)
```

It's also possible to inject variables into an HTML file.
In that case a `<script>` tag is injected into `<head>` as follows:

```html
<script>
  window.__ENV__ = "dev"
</script>
```

# 4. jsenvPluginPlaceholders

**applies**: during dev and build.

Replace placeholders declared in file contents.

```console
npm i --save-dev @jsenv/plugin-placeholders
```

```js
import { startDevServer } from "@jsenv/core"
import { jsenvPluginPlaceholders } from "@jsenv/plugin-placeholders"

startDevServer({
  rootDirectoryUrl: new URL("./", import.meta.url),
  plugins: [
    jsenvPluginPlaceholders({
      "./main.js": (urlInfo, context) => {
        return { __ENV__: context.dev ? "dev" : "build" }
      },
    }),
  ],
})
```

Assuming `"main.js"` content is the following:

```js
console.log(__ENV__)
```

The plugin would transform file content as follows:

```diff
- console.log(__ENV__)
+ console.log("dev")
```

# 5. jsenvPluginCommonJs

**applies**: during dev and build.

Transform file content written in commonjs into js modules. 

```console
npm i --save-dev @jsenv/plugin-commonjs
```

```js
import { jsenvPluginCommonJs } from "@jsenv/plugin-commonjs"

export const plugins = [
  jsenvPluginCommonJs({
    include: {
      "./main.js": true,
    }
  }),
]
```

Example of code converted from commonjs to js module:

```diff
- require("./file.js")
- module.exports.answer = 42
- console.log(process.env.NODE_ENV)

+ import("./file.js")
+ export const answer = 42
+ console.log("development") // would be "production" after build
```

Usually it's a package (a node module) that is written in commonjs format.
In that case configure `include` like this:

```js
jsenvPluginCommonJs({
  include: {
    "/**/node_modules/react/": true,
  }
})
```

# 6. jsenvPluginToolbar

**applies**: only during dev.

Inject a toolbar in html files. 
This toolbar display various info and can configure jsenv behaviour during dev; for instance to disable autoreload on change for a moment.

```console
npm i --save-dev @jsenv/plugin-toolbar
```

```js
import { jsenvPluginToolbar } from "@jsenv/plugin-toolbar"

export const plugins = [jsenvPluginToolbar()]
```

By default the toolbar is hidden, there is a discrete way to open it at the bottom right of the page.

![Title 2022-12-12 09-42-28](https://user-images.githubusercontent.com/443639/207000431-4948938b-a434-4a19-b80d-af918610382a.png)

When hovering this area, a small strip is displayed

![Title 2022-12-12 09-45-19](https://user-images.githubusercontent.com/443639/207000795-afa7cb84-5e7c-45ae-99e4-8150001db95e.png)

It can be clicked to open the toolbar

![Title 2022-12-12 09-46-14](https://user-images.githubusercontent.com/443639/207001058-3a04a103-8eaf-44ef-bd06-22b4621547dc.png)

The toolbar is composed as follows:

![Title 2022-12-13 14-03-55](https://user-images.githubusercontent.com/443639/207327042-433329a6-3008-44f1-9b36-d976d574be3d.png)

| Component           | Description                                                           |
| ------------------- | --------------------------------------------------------------------- |
| Index button        | Link to the index page                                                |
| Execution indicator | Displays state of this HTML page execution                           |
| Server indicator    | Displays state of connection with jsenv dev server                    |
| Settings button     | Button to open toolbar settings                                       |
| Close button        | Button to close the toolbar                                           |

# 7. jsenvPluginPreact

**applies**: during dev and build.

```console
npm i --save-dev @jsenv/plugin-preact
```

```js
import { jsenvPluginPreact } from "@jsenv/plugin-preact"

export const plugins = [jsenvPluginPreact()]
```

1. Transpile jsx in some files (".jsx" and ".tsx")
2. Inject `import { jsxDEV } from "preact-jsx-runtime"` in jsx files during dev
3. Inject `import { jsx } from "preact-jsx-runtime"` in jsx files during build
4. Inject `import.meta.hot` in jsx files (enable partial reload/HMR)
5. Inject preact devtools during dev
6. Inject name on preact hooks for preact devtools

# 8. jsenvPluginReact

**applies**: during dev and build.

```console
npm i --save-dev @jsenv/plugin-react
```

```js
import { jsenvPluginReact } from "@jsenv/plugin-react"

export const plugins = [jsenvPluginReact()]
```

1. Transpile jsx in some files (".jsx" and ".tsx")
2. Inject `import { jsx } from "react/jsx-dev-runtime"` in jsx files during dev
3. Inject `import { jsx } from "react/jsx-runtime"` in jsx files during build
4. Inject `import.meta.hot` in jsx files (enable partial reload/HMR)
5. Transpiles react packages from commonjs to js modules

<table>
 <tr>
  <td width="2000px" align="left" nowrap>
   <a href="F)-NPM-package">< F) NPM package</a>
  </td>
  <td width="2000px" align="right" nowrap>
   <a href="H)-Jsenv-plugin-API">> H) Jsenv plugin API</a>
  </td>
 </tr>
<table>