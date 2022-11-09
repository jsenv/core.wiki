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

Executing code above would log `undefined` but it's possible to set `window.__BACKEND_URL__` to a custom value:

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




