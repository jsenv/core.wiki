Jsenv browser support splits into "during dev" and "after build".
By default support after build is the same as during dev.
But support after build can be extended by configuration.
The table below presents the largest support that can be obtained.

| Browser           | During dev | After build |
| ----------------- | ---------- | ----------- |
| Chrome            | 64+        | 7+          |
| Safari            | 11.3+      | 5.1+        |
| Edge              | 79+        | 12+         |
| Firefox           | 67+        | 2+          |
| Opera             | 51+        | 12+         |
| Internet Explorer | ---        | ---         |
| Safari on IOS     | 12+        | 6+          |
| Samsung Internet  | 9.2+       | 1+          |

# 1. During development

During dev a browser matching the support should be used. Otherwise browser will likely fail to properly execute the code.

# 2. After build

As said before, by default support after build is the same as during dev.
If you need to support older browsers you must use a parameter called "runtimeCompat".

```diff
import { build } from "@jsenv/core"

await build({
  rootDirectoryUrl: new URL("../", import.meta.url),
  buildDirectoryUrl:new URL("../dist/", import.meta.url),
  entryPoints: {
    "./src/main.html": "index.html",
  },
+  runtimeCompat: {
+    chrome: "55",
+    edge: "15",
+    firefox: "52",
+    safari: "11",
+  },
})
```

Many transformations are performed to ensure the code generated will be compatible, **only if needed**:

- Transforming `<script type="module"></script>` into `<script></script>`
- Transforming `import` and `export`
- Transforming `async` and `await` into promises
- And many more...

## 2.1 Same build for all browsers

When `runtimeCompat` contains browsers not supporting `<script type="module"></script>` it is tempting to think the good thing to do is to generate 2 builds and use [`<script nomodule>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script#attr-nomodule)<sup>↗</sup>.

<!-- prettier-ignore -->
```html
<!-- this is NOT what jsenv does -->
<script
 type="module"
 src="/dist/main.js"
></script>
<script
  nomodule
  src="/dist/main.nomodule.js"
></script>
```

This has been tried on a big codebase served to a lot of users.
The result: there is no significant performance impact for users.
Moreover generating a second set of files has costs:

- Manual tests must be runned also on old browsers
- Automated tests as well
- Finally it takes more time to generate the build

For these reasons jsenv generates a single `<script>` tag.

```html
<!-- this is what jsenv does -->
<script src="/dist/main.nomodule.js"></script>
```

> **Note**
> It's still possible to obtain X set of files by calling `build` multiple times with their own `runtimeCompat` and `buildDirectoryUrl`.

## 2.2 Polyfills

Jsenv do not handle polyfills.

For example to be compatible with browsers that do not support Promise,
the Promise polyfill must be added (suggestion: using https://polyfill.io<sup>↗</sup>)

## 2.3 Executing files after build 

A simple file server can be used to serve build files and see the result of a build. Its preconfigured with command `npm run build:serve` in demos, see [start_build_server.mjs](https://github.com/jsenv/jsenv-core/blob/19bf167551e16998e438714314f082ce5adc5940/packages/create-jsenv/demo-web/scripts/start_build_server.mjs#L1)

<table>
 <tr>
  <td width="2000px" align="left" nowrap>
   <a href="B)-JavaScript-API">< B) JavaScript API</a>
  </td>
  <td width="2000px" align="right" nowrap>
   <a href="D)-Assets-and-workers">> D) Assets and workers</a>
  </td>
 </tr>
<table>
