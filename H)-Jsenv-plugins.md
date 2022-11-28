Official plugins written and maintained by jsenv.

- [1. jsenvPluginInjectGlobals](#1-jsenvPluginInjectGlobals)
- [2. jsenvPluginPlaceholders](#2-jsenvPluginPlaceholders)
- [3. jsenvPluginCommonJs](#3-jsenvPluginCommonJs)
- [4. jsenvPluginPreact](#4-jsenvPluginPreact)
- [5. jsenvPluginReact](#5-jsenvPluginReact)

Reminder: plugins are enabled via `plugins` parameter of [startDevServer](B\)-JavaScript-API#1-startDevServer) and [build](B\)-JavaScript-API#2-build).

# 1. jsenvPluginInjectGlobals

Inject JS globals into HTML or JS file contents.

```js
import { jsenvPluginInjectGlobals } from "@jsenv/core"

export const plugins = [
  jsenvPluginInjectGlobals({
    "./main.js": (urlInfo, context) => {
      return { __ENV__: context.scenarios.dev ? "dev" : "build" }
    },
  }),
]
```

Enable js files to do this:

```js
console.log(window.__ENV__)
```

In this example variables are injected into "main.js". When variables are injected into a js file, code is inserted at the top of the file as follows:

```js
window.__ENV__ = "dev"
```

It's also possible to inject variables into an HTML file. In that case a `<script>` tag is injected into `<head>` as follows:

```html
<script>
  window.__ENV__ = "dev"
</script>
```

Injecting globals into a JS file injects code at the top of the file.


# 2. jsenvPluginPlaceholders

Replace placeholders declared in file contents.

```js
import { jsenvPluginPlaceholders } from "@jsenv/core"

export const plugins = [
  jsenvPluginPlaceholders({
    "./main.js": (urlInfo, context) => {
      return { __ENV__: context.scenarios.dev ? "dev" : "build" }
    },
  }),
]
```

Enable js files to do this:

```js
console.log(__ENV__)
```

# 3. jsenvPluginCommonJs

Transform file content written in commonjs into js modules. 

```console
npm i --save-dev @jsenv/plugin-commonjs
```

```js
import { jsenvPluginCommonJs } from "@jsenv/plugin-commonjs"

export const plugins = [
  jsenvPluginCommonJs({
    include: {
      "./file.js": true,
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

# 4. jsenvPluginPreact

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

# 5. jsenvPluginReact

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
   <a href="G)-NPM-package">< G) NPM package</a>
  </td>
  <td width="2000px" align="right" nowrap>
   <a href="I)-Jsenv-plugin-API">> I) Jsenv plugin API</a>
  </td>
 </tr>
<table>