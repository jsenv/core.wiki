This page documents how jsenv can be used to generate an optimized version of source files into a directory.

# 1. How to build source files

A build will be added to a project with the following file structure:

<pre>
project/
  src/
    index.html
  package.json
</pre>

Adding a build have the following impacts on that file structure:

```diff
project/
+ dist/
+   index.html
+ scripts/
+    build.mjs
  src/
    index.html
  package.json
```


_scripts/build.mjs_:

```js
import { build } from "@jsenv/core"

await build({
  sourceDirectoryUrl: new URL("../src/", import.meta.url),
  buildDirectoryUrl: new URL("../dist/", import.meta.url),
  entryPoints: {
    "./index.html": "index.html"
  }
})
```

Before generating a build, install dependencies with the following command:

```console
npm i --save-dev @jsenv/core
```

Everything is ready, build can be generated with the following command:

```console
node ./scripts/build.mjs
```

It will display the following output in the terminal:

```console
build "./index.html"
✔ generate source graph (done in 0.01 second)
✔ generate build graph (done in 0.004 second)
✔ inject version in urls (done in 0.003 second)
--- build files ---  
- html : 1 (173 B / 100 %)
- total: 1 (173 B / 100 %)
```

# 2. Features

## 2.1 Resource hints

TODO:
- [ ] When code splitting introduce intermediate files, resource hints are injected (show example with source code + terminal output) 
- [ ] if file is bundled, resource hint is removed + a warning is logged (show example with source code + terminal output)
- [ ] if there is useless resource hint(s), warning as well in the console (show example with source code + terminal output)
- [ ] Attributes are updated to match the generated files (rel="modulepreload", crossorigin, ...) (show example with source code + terminal output)
- [ ] href use the versioned url

## 2.2 Precise cache invalidation

TODO:
- [ ] Jsenv maintains a global mapping leading to versioned urls -> when a file is modified, only that file cache needs to be invalidated (maybe a link to https://bundlers.tooling.report/hashing/avoid-cascade/?)

## 2.3 Service worker symbiosis 

TODO: 
- [ ] If a service worker is used, jsenv build injects resources info into service worker. Can be used to let service worker put all resources into browser cache and make page work offline for instance.

## 2.4 Ignoring urls

TODO: 
- [ ] Explain + code example about `ignore:` that can be used to preserve urls during build (useful to keep placeholders that are not meant to lead to actual files)

# 3. JavaScript API

## 3.1 build

```js
import { build } from "@jsenv/core"

const buildResult = await build({
  sourceDirectoryUrl: new URL("../src/", import.meta.url),
  buildDirectoryUrl: new URL("../dist/", import.meta.url),
  entryPoints: {
    "./main.html": "main.html"
  },
})
```

Minification and bundling must be activated using [2.1.5 plugins](#215-plugins). The resulting code looks as below:

```js
import { build } from "@jsenv/core"
import { jsenvPluginBundling } from "@jsenv/plugin-bundling"
import { jsenvPluginMinification } from "@jsenv/plugin-minification"

const buildResult = await build({
  sourceDirectoryUrl: new URL("../src/", import.meta.url),
  buildDirectoryUrl: new URL("../dist/", import.meta.url),
  entryPoints: {
    "./main.html": "main.html"
  },
  plugins: [
    jsenvPluginBundling(),
    jsenvPluginMinification(),
  ],
})
```

### 3.1.1 sourceDirectoryUrl

String or a url object leading to source files.

### 3.1.2 buildDirectoryUrl

String or url object leading to a directory where files will be written.

### 3.1.3 entryPoints

Object describing project entry points. Keys are relative path leading to files, values becomes the name of the file inside the build directory.

### 3.1.4 runtimeCompat

Object describing the desired compatibility with runtime versions. 
Code generated will be compatible with the version of these runtimes.
Read more in [E) Browser-support](E\)-Browser-support#2-after-build).

### 3.1.5 plugins

Array of custom jsenv plugins that will be used while building files.  
Read more in [I) Jsenv-plugins](I\)-Jsenv-plugins).

### 3.1.6 versioning

Boolean controlling if url specifiers are versioned inside build file contents.

Effect of disabling versioning on a js module:

```diff
- import "/js/file.js?v=16e5f70d"
+ import "/js/file.js"
```

### 3.1.7 versioningMethod

When versioningMethod is not specified, the version is injected as url search param

```js
import "/js/file.js?v=16e5f70d"
```

When versioningMethod is `"filename"` the version is part of the file name in the build directory.

```diff
- import "/js/file.js?v=16e5f70d"
+ import "/js/file-16e5f70d.js"
```

### 3.1.8 assetsDirectory

A string representing where assets files are written in the build directory. 

For a build directory named "dist" a typical build end up with a file structure similar to:

```
dist/
  js/
    main.js
    app.js
  css/
    main.css
  main.html
```

Using `assetsDirectory: "assets/"` would change that structure to:

```
dist/
  assets/
    js/
      main.js
      app.js
    css/
      main.css
  main.html
```

### 3.1.9 base

A string used to prefix all asset url specifiers.

Using `base: "https://cdn.example.com"` puts base in front of every url specifiers. Applied to an import inside a js module it would have the following effect: 

```diff
- import "/js/file.js"
+ import "https://cdn.example.com/js/file.js"
```

### 3.1.10 sourcemaps

Same as `sourcemaps` in [B) Dev](./B\)-Dev#315-sourcemaps) but default value is `"none"`

## 3.2 startBuildServer

Start a server for build files; Acts as a server for static files without any logic.

```js
import { startBuildServer } from "@jsenv/core"

const buildServer = await startBuildServer({
  buildDirectoryUrl: new URL("../dist/", import.meta.url),
  port: 8000,
})
```

### 3.2.1 buildDirectoryUrl

A string or url leading to the directory where build files are written. This parameter is **required**.

### 3.2.2 port

Number listened by the build server (default is 9779). `0` listen a random available port.

### 3.2.3 https

Same as https in [B) Dev](./B\)-Dev#313-https)