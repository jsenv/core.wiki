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

By default, when dev server is requested at the root url (/) it serves an HTML page listing a subset of files from the root directory. This behaviour is resumed in the following screenshot:

![explorer groups and tabs screenshot](https://user-images.githubusercontent.com/443639/200571930-a64429a4-3028-42bd-96e9-76610e9f228c.png)

`explorer` parameter can be used to customize the groups and associate files with each group. The ability to use `*` and `**` is detailed in https://github.com/jsenv/jsenv-core/tree/main/packages/url-meta#common-pattern-example.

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