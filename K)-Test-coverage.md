⚠️ Documentation in progress ⚠️ 

The HTML coverage can be opened in a browser:

![Code coverage report for sum js 2023-05-11 09-46-17](https://github.com/jsenv/core/assets/443639/4190f398-86e7-4fb9-8c80-c4651d5ef9fd)

When coverage is enabled and tests are runned on multiple browser, you'll encounter the following warning:

```console
Coverage conflict on "./src/file.js", found two coverage that cannot be merged together: v8 and istanbul. The istanbul coverage will be ignored.
--- details ---
This happens when a file is executed on a runtime using v8 coverage (node or chromium) and on runtime using istanbul coverage (firefox or webkit)
--- suggestion ---
disable this warning with coverageV8ConflictWarning: false
--- suggestion 2 ---
force coverage using istanbul with coverageMethodForBrowsers: "istanbul"
```

Consequently code specific to firefox and webkit is considered as not covered:

![image](https://github.com/jsenv/core/assets/443639/82d6f628-b4e0-412a-a1a4-15fda409b0ff)

By default coverages from firefox and webkit are ignored because:
- Chromium coverage is collected using v8
- Firefox and Webkit coverage are collected using istanbul
- v8 coverage and istanbul coverages cannot be merged, see https://github.com/istanbuljs/v8-to-istanbul/issues/144
- v8 coverage is faster and more precise
- coverage from Chromium only is enough

It's still possible to obtain coverage from all browsers by using coverageMethodForBrowsers: "istanbul":
