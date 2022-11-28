# 1. import.meta.dev

`import.meta.dev` can be used to make code behave differently during dev and after build.<br />
During build code specific to dev will be removed by [rollup tree shaking](https://rollupjs.org/guide/en/#tree-shaking)<sup>↗</sup>


```js
if (import.meta.env) {
  console.log("during dev") // logged when executing source files
}
else {
  console.log("after build") // logged when executing files after build
}
```

# 2. JS Globals

Jsenv can inject global variables that can be used in JavaScript.

For example it can set `window.__BACKEND_URL__`.

```js
console.log(window.__BACKEND_URL__)
```

☝️ Executing code above would log `undefined` by default.<br />
[jsenvPluginInjectGlobals](H\)-Jsenv-plugins#1-jsenvplugininjectglobals) can be used to set `window.__BACKEND_URL__`.

```js
import { jsenvInjectGlobals } from "@jsenv/core"

export const plugins = [
  jsenvInjectGlobals({
    "./main.html": async (urlInfo, context) => {
      return {
        __BACKEND_URL__: context.scenarios.dev ? "http://localhost:8000/" : "https://example.com"
      }
    },
  })
]
```

- The code above assumes your project have an html file named "main.html".
- `plugins` must be passed to [startDevServer](B\)-JavaScript-API#1-startDevServer) and [build](B\)-JavaScript-API#2-build).
- Injecting globals into an HTML file results into a script tag injected asap (in `<head>`).
   ```diff
   + <script>
   +  window.__BACKEND_URL__ = "http://localhost:8000/"
   + </script>
   ```
- Injecting globals into a JS file results into JS injected asap.
   ```diff
   + window.__BACKEND_URL__ = "http://localhost:8000/"
     console.log(window.__BACKEND_URL__)
   ```

# 3. Placeholders

```js
console.log(__DEMO_PLACEHOLDER__)
```

Executing code above would throw `ReferenceError: __DEMO_PLACEHOLDER__ is not defined`.  
But it's possible to set `__DEMO_PLACEHOLDER__` to a custom value:

```js
import { jsenvPluginPlaceholders } from "@jsenv/core"

export const plugins = [
  jsenvPluginPlaceholders({
    "./demo.js": (urlInfo, context) => {
      return {
        __DEMO_PLACEHOLDER__: "Hello world"
      }
    }
  })
]
```

- The code above assumes js file containing placeholders is named "demo.js"
- `plugins` must be passed to [startDevServer](B\)-JavaScript-API#1-startDevServer) and [build](B\)-JavaScript-API#2-build).

<table>
 <tr>
  <td width="2000px" align="left" nowrap>
   <a href="E)-Import-resolution">< E) Import resolution</a>
  </td>
  <td width="2000px" align="right" nowrap>
   <a href="G)-NPM-package">> G) NPM package</a>
  </td>
 </tr>
<table>






