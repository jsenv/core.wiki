Reference to files are resolved like a browser would. For example a reference to "bunny.png" in a css file:

```css
background-image: url("./bunny.jpg");
```

is resolved by standard url resolution:

```js
new URL("./bunny.png", baseUrl)
```
 
Inside js modules url resolution is augmented with [1. Node ESM resolution](#1-node-esm-resolution) and [2. FileSystem magic redirection](#2-filesystem-magic-redirection).

Example of js module reference:

```js
import { something } from "amazing-package"
```

# 1. Node ESM resolution

Without it, the code below would throw in a browser:

```js
import "amazing-package"
```

To be compatible with browsers, "amazing-package" must be resolved and transformed into:

```js
import "/node_modules/amazing-package/index.js"
```

Jsenv does this by default.
Moreover, the whole Node ESM resolution is implemented so the following logic can be used:

- [Self referencing a package using its name](https://nodejs.org/docs/latest-v18.x/api/packages.html#self-referencing-a-package-using-its-name)<sup>↗</sup>
- [Subpath exports](https://nodejs.org/docs/latest-v18.x/api/packages.html#subpath-exports)<sup>↗</sup>
- [Subpath imports](https://nodejs.org/docs/latest-v18.x/api/packages.html#subpath-imports)<sup>↗</sup>

If you don't use NPM packages you can disable node esm resolution

```diff
import { startDevServer } from "@jsenv/core"

await startDevServer({
  rootDirectoryUrl: new URL("../", import.meta.url),
+ urlResolution: {
+    js_module: { node_esm: false },
+ },
})
```

# 2. FileSystem magic redirection

The code below would throw 404 in a browser (assuming there is no "file" but "file.js")

```js
import "./file"
```

"file" must be resolved and transformed into:

```js
import "./file.js"
```

If not needed, magic redirection can be disabled.

```diff
import { startDevServer } from "@jsenv/core"

await startDevServer({
  rootDirectoryUrl: new URL('../', import.meta.url),
+ fileSystemMagicRedirection: false,
})
```

> **Warning**
> File system magic redirection must be enabled if a dependency (code inside node_modules) is using import without extensions.

<table>
 <tr>
  <td width="2000px" align="left" nowrap>
   <a href="D)-Assets-and-workers">< D) Assets and workers</a>
  </td>
  <td width="2000px" align="right" nowrap>
   <a href="F)-Dev-mode-and-variables">> F) Dev mode and variables</a>
  </td>
 </tr>
<table>
