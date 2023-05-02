# 1. import.meta.dev

`import.meta.dev` can be used to make code behave differently during dev and after build.<br />
During build code specific to dev is marked as dead and removed. 


```js
if (import.meta.dev) {
  console.log("during dev") // logged when executing source files
}
else {
  console.log("after build") // logged when executing files after build
}
```

<table>
 <tr>
  <td width="2000px" align="left" nowrap>
   <a href="J)-Jsenv-plugin-API">< J) Jsenv plugin API</a>
  </td>
 </tr>
<table>