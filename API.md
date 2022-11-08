## startDevServer

```js
import { startDevServer } from "@jsenv/core"

const devServer = await startDevServer({
  rootDirectoryUrl: new URL('./', import.meta.url),
})
console.log(devServer.origin)
devServer.stop()
```

### Main parameters

#### rootDirectoryUrl

`rootDirectoryUrl` is a string or an url object leading to your project directory. This parameter is **required**, an example value could be `"file:///Users/dmail/demo/"`.

### explorer

`explorer` is an object used to configure what files are explorable in your project. This parameters is optional with a default value configured to create groups for source and test files.  

This parameter must be an object composed of other objects where keys are relative or absolute urls. These urls are allowed to contain `*` and `**` that will be used for pattern matching as documented in https://github.com/jsenv/jsenv-core/tree/main/packages/url-meta#common-pattern-example.

Each group declared is turned into a tab in the dev server index page. 

![explorer groups and tabs screenshot](https://user-images.githubusercontent.com/443639/200571930-a64429a4-3028-42bd-96e9-76610e9f228c.png)

### Advanced parameters 

# executeTestPlan

### Main parameters

### Advanced parameters 

# build

### Main parameters

### Advanced parameters 

# startBuildServer

### Main parameters

### Advanced parameters 