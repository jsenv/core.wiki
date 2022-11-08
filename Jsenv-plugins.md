Jsenv plugins are objects that can be used to hook into jsenv. 

The code below exports a function creating a jsenv plugin. The plugin shows all the properties and methods that have a special meaning for jsenv.

```js
export const createAJsenvPlugin = () => {
  return {
    name: "my_plugin",
    appliesDuring: "*",
    init: (context) => {},
    destroy: () => {},
    resolveUrl: (reference, context) => {},
    redirectUrl: (reference, context) => {},
    fetchUrlContent: async (urlInfo, context) => {},
    transformUrlContent: async (urlInfo, context) => {},
    transformUrlSearchParams: (reference, context) => {},
    formatUrl: (reference, context) => {},
    bundle: async (urlInfos, context) => {},
    optimizeUrlContent: async (urlInfo, context) => {},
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

## initilization

Usually the logic around the plugin goes at the beginning of the factory function

```js
export const createMyPlugin = () => {
  // some logic, helper functions, etc...
  
  return {
    name: "my_plugin"
  }
}
```

In rare cases this logic depends on info available in `context`, such as `rootDirectoryUrl`. In that case the combination of `init` and `destroy` and be used as shown below:

```js
export const createMyPlugin = () => {
  let timeout
  
  return {
    name: "my_plugin",
    init: (context) => {
      timeout = setTimeout(() => {
        console.log(context.rootDirectoryUrl)
      }, 1000)     
    },
    destroy: () => {
      clearTimeout(timeout)
      timeout = null
    }
  }
}
``` 

## resolveUrl

Controls how a reference is resolved to an url. Among other things, this is used internally to implement node module resolution.

```js
export const createMyPlugin = () => {
  return {
     name: "my_plugin",
     resolveUrl: (reference) => {
        if (reference.specifier === "react") {
          return "file:///Users/dmail/node_modules/react/index.js"
        }
     }
  }
}
```

The resolved url will be updated in the code meaning the plugin above has the following effect on code:

```diff
- import "react"
+ import "/node_modules/react/index.js"
```

## redirectUrl

Allow to redirect a resolved url. Among other things, this is used internally to implement filesystem magic redirection (auto append file extension).

```js
export const createMyPlugin = () => {
  return {
     name: "my_plugin",
     resolveUrl: (reference) => {
        if (!reference.url.endsWith(".js")) {
          return `${reference.url}.js`
        }
     }
  }
}
```

The plugin above has the following effect on code:

```diff
- import "file"
+ import "file.js"
```

## fetchUrlContent

Retrieve a content + contentType from an url. Among other things, this is used internally to read file from disk.

```js
import { readFileSync } from "node:fs"

export const createMyPlugin = () => {
  return {
     name: "my_plugin",
     fetchUrlContent: (urlInfo) => {
        if (urlInfo.url.startsWith("file:")) {
          const content = readFileSync(new URL(urlInfo.url), { encoding: "utf8" })
          return {
            content,
            contentType: "text/javascript"
          }
        }
     }
  }
}
```

## transformUrlContent

Allow to modify the original content fetched from an url. This could typically be used to transform JSX into js.

```js
export const createMyPlugin = () => {
  return {
     name: "my_plugin",
     transformUrlContent: (urlInfo) => {
        const originalContent = urlInfo.content
        const content = originalContent.replace("foo", "bar")
        return {
          content,
          sourcemap: null,
        }
     }
  }
}
```

Enabling the plugin above would transform code as follows:

```diff
- console.log("foo")
+ console.log("bar")
```

## transformUrlSearchParams

This hook allow to inject url search params into a reference.

```js
export const createMyPlugin = () => {
  return {
     name: "my_plugin",
     transformUrlSearchParams: (reference) => {
        if (reference.specifier.includes("demo.js")) {
          return {
            foo: "bar"
          }
        }
     }
  }
}
```

Enabling the plugin above would transform code as follows:

```diff
- import "./demo.js"
+ import "./demo.js?foo=bar"
```

## formatUrl

This hook allow to control the final url that will be in the code.

```js
export const createMyPlugin = () => {
  return {
     name: "my_plugin",
     formatUrl: (reference) => {
        if (reference.specifier.includes("demo.js")) {
          return "dist/demo.js"
        }
     }
  }
}
```

Enabling the plugin above would transform code as follows:

```diff
- import "./demo.js"
+ import "./dist/demo.js"
```

## bundle

This hook is called only during build. It is used by jsenv to bundle js module files with rollup and css files with parcel.

## optimizeUrlContent

This hook is called only during build. It is used by jsenv to minify files using terser, parcel, and html-minifier


