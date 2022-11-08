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

#### plugins

`plugins` is an array of custom [jsenv plugins](Jsenv-plugins) that will be used by the dev server.

#### explorer

By default, when dev server is requested at the root url (/) it serves an HTML page listing a subset of files from the root directory. This behaviour is resumed in the following screenshot:

![explorer groups and tabs screenshot](https://user-images.githubusercontent.com/443639/200571930-a64429a4-3028-42bd-96e9-76610e9f228c.png)

`explorer` parameter can be used to customize the groups and associate files with each group. The ability to use `*` and `**` is detailed in https://github.com/jsenv/jsenv-core/tree/main/packages/url-meta#common-pattern-example.

#### ribbon

By default, dev server injects an orange ribbon at the top right of HTML files. `ribbon` can be used to disable the injection of this ribbon.


### Advanced parameters 

#### clientFiles

`clientFiles` is an object used to configure the list of files watched by the dev server. This parameter is optional and configured with a default value of 

```json
{
  "./src/": true,
  "./tests/": true,
  "./package.json": true,
}
```

# executeTestPlan

### Main parameters

### Advanced parameters 

# build

### Main parameters

#### runtimeCompat

This parameter can also be passed to startDevServer. When this happens dev server uses this information to warn in case dev server uses code that would be supported during dev but not after build

### Advanced parameters 

# startBuildServer

### Main parameters

### Advanced parameters 