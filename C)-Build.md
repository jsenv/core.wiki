This page documents how jsenv can be used to generate an optimized version of source files into a directory.

# 1. Adding build script

The build will be added to a project with the following file structure:

<pre>
project/
  src/
    index.html
  package.json
</pre>

Adding the build have the following impacts on that file structure:

```diff
project/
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

# 2. JavaScript API

# 2.1 build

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

### 2.1.1 sourceDirectoryUrl

String or a url object leading to source files.

### 2.1.2 buildDirectoryUrl

String or url object leading to a directory where files will be written.

### 2.1.3 entryPoints

Object describing project entry points. Keys are relative path leading to files, values becomes the name of the file inside the build directory.

### 2.1.4 runtimeCompat

Object describing the desired compatibility with runtime versions. 
Code generated will be compatible with the version of these runtimes.
Read more in [E) Browser-support](E\)-Browser-support#2-after-build).

### 2.1.5 plugins

Array of custom jsenv plugins that will be used while building files.  
Read more in [I) Jsenv-plugins](I\)-Jsenv-plugins).

### 2.1.6 versioning

Boolean controlling if url specifiers are versioned inside build file contents.

Effect of disabling versioning on a js module:

```diff
- import "/js/file.js?v=16e5f70d"
+ import "/js/file.js"
```

### 2.1.7 versioningMethod

When versioningMethod is not specified, the version is injected as url search param

```js
import "/js/file.js?v=16e5f70d"
```

When versioningMethod is `"filename"` the version is part of the file name in the build directory.

```diff
- import "/js/file.js?v=16e5f70d"
+ import "/js/file-16e5f70d.js"
```

### 2.1.8 assetsDirectory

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

### 2.1.9 base

A string used to prefix all asset url specifiers.

Using `base: "https://cdn.example.com"` puts base in front of every url specifiers. Applied to an import inside a js module it would have the following effect: 

```diff
- import "/js/file.js"
+ import "https://cdn.example.com/js/file.js"
```

### 2.1.10 sourcemaps

Build generates source mappings and puts a comment into the generated files to let browser remap to original file contents. This behaviour can be configured with `sourcemaps` using one of the following values: 

| Value      | Description                                                                    |
| ---------- | ------------------------------------------------------------------------------ |
| `"inline"` | Generate source mappings and inline them as base64 into a sourcemap comment    |
| `"file"`   | Generate separate files for source mappings with comment pointing on that file |
| `"none"`   | Source mappings are not generated; also disables sourcemap comment injection   |

The default value is `"none"`

## 2.2 startBuildServer

Start a server for build files; Acts as a server for static files without any logic.

```js
import { startBuildServer } from "@jsenv/core"

const buildServer = await startBuildServer({
  buildDirectoryUrl: new URL("../dist/", import.meta.url),
  port: 8000,
})
```

### 2.2.1 buildDirectoryUrl

A string or url leading to the directory where build files are written. This parameter is **required**.

### 2.2.2 port

Number listened by the build server (default is 9779). `0` listen a random available port.

### 2.2.3 https

Same as https in [B) Dev](./B\)-Dev#213-https)