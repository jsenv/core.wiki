This documentation shows how to influence code behaviour

## import.meta.dev

```js
if (import.meta.env) {
  console.log("during dev") // logged when executing source files
}
else {
  console.log("after build") // logged when executing files after build
}
```

## JS Globals

```js
console.log(window.__BACKEND_URL__)
```

Executing code above would log `undefined`.  
But it's possible to set `window.__BACKEND_URL__` to a custom value:

```js
import { jsenvInjectGlobals } from "@jsenv/core"

const htmlFileUrl = new URL("./main.html", import.meta.url)
export const plugins = [
  jsenvInjectGlobals({
    [htmlFileUrl]: async (urlInfo, context) => {
      return {
        __BACKEND_URL__: context.scenarios.dev ? "http://localhost:8000/" : "https://example.com"
      }
    },
  })
]
```

- The code above assumes your project have an html file named "main.html".
- `plugins` must be passed to [startDevServer](API#startDevServer) and [build](API#build) functions.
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

## JS placeholders

```js
console.log(__DEMO_PLACEHOLDER__)
```

Executing code above would throw `ReferenceError: __DEMO_PLACEHOLDER__ is not defined`.  
But it's possible to set `__DEMO_PLACEHOLDER__` to a custom value:

```js
import { replacePlaceholders } from "@jsenv/core"

const jsFileUrl = new URL("./demo.js", import.meta.url)
const createMyJsenvPlugin = () => {
  return {
    name: "my_plugin",
    appliesDuring: "*",
    transformUrlContent: (urlInfo, context) => {
      if (urlInfo.url === jsFileUrl.href) {
        const { content, sourcemap } = replacePlaceholders(urlInfo.content, {
          __DEMO_PLACEHOLDER__: JSON.stringify("Hello world")
        })
        return { content, sourcemap }
     }
    }
  }
}

export const plugins = [
  createMyJsenvPlugin()
]
```

- The code above assumes js file containing placeholders is named "demo.js"
- `plugins` must be passed to [startDevServer](API#startDevServer) and [build](API#build) functions.








