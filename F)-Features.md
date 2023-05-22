# 1. Node ESM resolution

Jsenv implements Node ESM resolution inside js modules.  
Without it, the code below would throw in a browser:

```js
import "amazing-package"
```

To be compatible with browsers, "amazing-package" must be resolved and transformed into:

```js
import "/node_modules/amazing-package/index.js"
```

The whole Node ESM resolution is implemented so the following can also be used:

- [Self referencing a package using its name](https://nodejs.org/docs/latest-v18.x/api/packages.html#self-referencing-a-package-using-its-name)<sup>↗</sup>
- [Subpath exports](https://nodejs.org/docs/latest-v18.x/api/packages.html#subpath-exports)<sup>↗</sup>
- [Subpath imports](https://nodejs.org/docs/latest-v18.x/api/packages.html#subpath-imports)<sup>↗</sup>

It is possible to control in which files node esm resolution applies, code below would enable it inside HTML and CSS:

```diff
import { startDevServer } from "@jsenv/core";

await startDevServer({
  sourceDirectoryUrl: new URL("../src/", import.meta.url),
+ nodeEsmResolution: {
+    html: true,
+    css: true,
+ },
});

import { build } from "@jsenv/core";

await build({
  sourceDirectoryUrl: new URL("../src/", import.meta.url),
  buildDirectoryUrl: new URL("../dist/", import.meta.url),
  entryPoints: { "./main.html": "main.html" },
+ nodeEsmResolution: {
+    html: true,
+    css: true,
+ },
});
```

# 2. File magic extensions

> **Warning**
> Magic extensions are fading away from the JavaScript ecosystem, it's recommended to avoid them. However many packages are still relying on this behaviour.

Jsenv implements file magic extensions inside js modules.  
Without it the code below would throw 404 in a browser (assuming there is no "file" but "file.js")

```js
import "./file"
```

"file" must be resolved and transformed into:

```js
import "./file.js"
```



Magic extensions can be disabled as follows:

```diff
import { startDevServer } from "@jsenv/core";

await startDevServer({
  sourceDirectoryUrl: new URL('../', import.meta.url),
+ fileSystemMagicRedirection: false,
});

import { build } from "@jsenv/core";

await build({
  sourceDirectoryUrl: new URL("../src/", import.meta.url),
  buildDirectoryUrl: new URL("../dist/", import.meta.url),
  entryPoints: { "./main.html": "main.html" },
+ fileSystemMagicRedirection: false,
});
```

<table>
 <tr>
  <td width="2000px" align="left" nowrap>
   <a href="F)-Assets-and-workers">< F) Assets and workers</a>
  </td>
  <td width="2000px" align="right" nowrap>
   <a href="H)-NPM-package">> H) NPM package</a>
  </td>
 </tr>
<table>
