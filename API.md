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

Can be used to disable the orange ribbon (see screenshot below) injected on HTML files.

![ribbon screenshot](https://user-images.githubusercontent.com/443639/200582214-6506c71b-8557-488b-9572-43a13e549322.png)

### Advanced parameters 

#### clientAutoreload

Can be used to prevent autoreload when a file changes. It controls both partial reload (hot module replacement) and full reload.

#### clientFiles

`clientFiles` is an object used to configure the list of files watched by the dev server. This parameter is optional and configured with a default value of 

```json
{
  "./src/": true,
  "./tests/": true,
  "./package.json": true,
}
```

#### sourcemaps

Dev server generate source mappings and put a comment into the generated files to let browser remap to original file contents. This behaviour can be configured with `sourcemaps` using one of the following values: 

| Value      | Description                                                                    |
| ---------- | ------------------------------------------------------------------------------ |
| `"inline"` | Generate source mappings and inline them in a sourcemap comment base64         |
| `"file"`   | Generate separate files for source mappings with comment pointing on that file |
| `"none"`   | Source mappings are not generated; also disables sourcemap comment injection   |

The default value is `"inline"`

# executeTestPlan

### Main parameters

### Advanced parameters 

# build

### Main parameters

#### runtimeCompat

This parameter can also be passed to startDevServer. When configured the dev server uses runtimeCompat to warn in case code is supported during dev but not after build.

### Advanced parameters 

# startBuildServer

### Main parameters

### Advanced parameters 