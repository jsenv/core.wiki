# 1. import.meta.dev

`import.meta.dev` can be used to make code behave differently during dev and after build.<br />
During build code specific to dev is marked as dead and removed. 

```js
if (import.meta.dev) {
  console.log("during dev"); // logged when executing source files
}
else {
  console.log("after build"); // logged when executing files after build
}
```

# 2. Inlining

It can be handy to put code that is meant to be inlined in a separate file.  
This is doable by adding `inline` query parameter when referencing a file.

_demo.html_:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Title</title>
    <meta charset="utf-8" />
    <link rel="icon" href="data:," />
  </head>

  <body>
    <script src="./demo.js?inline"></script>
  </body>
</html>
```

_demo.js_:

```js
console.log("Hello world");
```

Dev server and build ensure "demo.js" gets inlined into "demo.html" as follows:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Title</title>
    <meta charset="utf-8" />
    <link rel="icon" href="data:," />
  </head>

  <body>
    <script>console.log("Hello world")</script>
  </body>
</html>
```

Inlining can also be used to inline code written as js module:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Title</title>
    <meta charset="utf-8" />
    <link rel="icon" href="data:," />
  </head>

  <body>
    <script src="./demo.js?as_js_classic&inline"></script>
  </body>
</html>
```

Read more about `as_js_classic` query parameter in [jsenvPluginAsJsClassic](I\)-Jsenv-plugins#6-jsenvPluginAsJsClassic) 

<table>
 <tr>
  <td width="2000px" align="left" nowrap>
   <a href="J)-Jsenv-plugin-API">< J) Jsenv plugin API</a>
  </td>
  <td width="2000px" align="right" nowrap>
   <a href="L)-Usage-with-nodejs">> L) Usage with Node.js</a>
  </td>
 </tr>
<table>