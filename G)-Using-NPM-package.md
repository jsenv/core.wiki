Let's say you want to execute the following HTML using a package called `"amazing-package"`.

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf8" />
    <link rel="icon" href="data:," />
  </head>
  <body>
    <script type="module">
      import { doSomethingAmazing } from "amazing-package"

      doSomethingAmazing()
    </script>
  </body>
</html>
```

You need to do the following:

1. Check package exports
2. Adapt to the module format

## 1. Check package exports

The way to use a NPM package depends on how it's written. Especially the file that will imported from this package.

Check the files exported by the package, how they are written and deduce the module format.

| Code found in the file      | Module format                            |
| --------------------------- | ---------------------------------------- |
| `import`, `export`          | ESModule                                 |
| `require`, `module.exports` | CommonJS                                 |
| `window.name = value`       | Global (also called UMD, or IIFE)        |

If several format are available, jsenv will pick the right one according to https://nodejs.org/api/packages.html#community-conditions-definitions.

## 2. Adapt to the module format

According to module format deduced at step 1, do one of the following:

### 2.1 ESModule

Nothing special to do, can be imported directly.

### 2.2 CommonJS

A browser cannot execute code written in CommonJS, it was invented by and for Node.js.
Code must be converted to import/export.
This can be achieved using `jsenvPluginCommonJs` documented in [G) Jsenv plugins](G\)-Jsenv-plugins#5-jsenvPluginCommonJs)

### 2.3 Global

Import and simply read what was written on `window`. As in the example below applied to jQuery.

```js
import "jquery"

const jquery = window.$
```

#### 2.3.1 Global and this 

Some packages throw when imported with an error saying `Cannot set property 'xxx' of undefined`. This happens because, in a js module, this at the top level is undefined.

See [video-dev/hls.js/#2911](https://github.com/video-dev/hls.js/issues/2911)<sup>↗</sup> for example.

In this situation `?as_js_module` can be added as shown below:

```js
import "hls.js?as_js_module"

window.Hls
```

<table>
 <tr>
  <td width="2000px" align="left" nowrap>
   <a href="G)-Import-resolution">< G) Import resolution</a>
  </td>
  <td width="2000px" align="right" nowrap>
   <a href="I)-Jsenv-plugins">> I) Jsenv plugins</a>
  </td>
 </tr>
<table>
