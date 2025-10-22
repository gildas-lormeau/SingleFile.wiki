Minimum working example (see https://github.com/gildas-lormeau/single-file-core/issues/4)

```ts
import { writeFile } from "fs/promises"

import { chromium } from "playwright"
// @ts-expect-error
import { getHookScriptSource, getScriptSource, getZipScriptSource } from "single-file-cli/lib/single-file-script.js"

// Fix Access-Control errors when saving resources
const browser = await chromium.launch({ args: ["--disable-web-security"] })
const page = await browser.newPage()

// https://github.com/gildas-lormeau/single-file-cli/blob/v2.0.75/lib/cdp-client.js#L235-L243
await page.addInitScript({ content: getHookScriptSource() })
await page.addInitScript({ content: (await getScriptSource({})) + "; window.singlefile = singlefile" })

await page.goto("https://developer.mozilla.org/en-US/")
await page.waitForTimeout(3000)

// https://github.com/gildas-lormeau/single-file-cli/blob/v2.0.75/single-file-cli-api.js#L258
// https://github.com/gildas-lormeau/single-file-cli/blob/v2.0.75/lib/cdp-client.js#L332
// https://github.com/gildas-lormeau/single-file-core/blob/212a657/single-file.js#L125
// @ts-expect-error
const pageData = await page.evaluate(async options => await singlefile.getPageData(options), {
  zipScript: getZipScriptSource(),
  // Some flags in the link below should work; just convert them to CamelCase
  // https://github.com/gildas-lormeau/single-file-cli/blob/v2.0.75/options.js#L33-L159
  // For example,
  blockImages: true,
  compressHTML: false
})

await page.close()
await browser.close()
await writeFile("./mdn.html", pageData.content)
```