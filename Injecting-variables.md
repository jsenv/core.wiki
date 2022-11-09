Transform HTML or JavaScript to inject values on window. JavaScrpipt becomes capable toThe goal is then to read these info  JavaScript. that becomes accessible to JavaScript on window.
Usage example:

```js
import { startDevServer, jsenvPluginInjectGlobals } from "@jsenv/core"

const mainHtmlFileUrl = new URL("./main.html", import.meta.url)
const mainJsFileUrl = new URL("./main.js", import.meta.url)
startDevServer({
  rootDirectoryUrl: new URL("./", import.meta.url),
  plugins: [
    jsenvPluginInjectGlobals({
      [indexHtmlFileUrl]: async () => {
        return { FOO: "foo" }
      },
      [mainJsFileUrl]: () => {
        return { DEMO: true }
      }
    })
  ]
})
```

☝️ Code above have the following effects:

1. Injecting a script at the top of "main.html"

   ```diff
   + <script>
   +   Object.assign(window, { FOO: "foo" })
   + </script>
   ```

2. Injecting code at the top of "main.js"

   ```diff
   + Object.assign(window, { DEMO: true })
   ```



