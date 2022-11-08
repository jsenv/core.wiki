Jsenv plugins are objects that can be used to hook into jsenv. 

The code below exports a function creating a jsenv plugin. The plugin shows all the properties and methods that have a special meaning for jsenv.

```js
export const createAJsenvPlugin = () => {
  return {
    name: "my_plugin",
    appliesDuring: "*",
    init: (context) => {},
    resolveUrl: (reference, context) => {},
    redirectUrl: (reference, context) => {},
    fetchUrlContent: (urlInfo, context) => {},
    transformUrlContent: (urlInfo, context) => {},
    transformUrlSearchParams: (reference, context) => {},
    formatUrl: (reference, context) => {},
    finalizeUrlContent: (urlInfo, context) => {},
    bundle: (urlInfos, context) => {},
    optimizeUrlContent: (urlInfo, context) => {},
    destroy: () => {},
  }
}
```

## name

The name of the plugin, used for log and debug purposes.

## appliesDuring

Controls if the plugin applies or is ignored.

| value   | effect                                 |
| ------- | -------------------------------------- |
| `"\*"`    | applied during dev and build           |
| `"dev"`   | applied by the dev server (during dev) |
| `"build"` | applied during the build               |

## init

```js
export const createMyPlugin = () => {
  return {
    init: (context) => {
      console.log(context.rootDirectoryUrl)
    }
  }
}
``` 

Usually the logic around the plugin goes at the beginning of the factory function (`createMyPlugin` in the code above).
`init` can be used when the logic needs to access params available in `context` such as `rootDirectoryUrl`.

