1. Create a [`manifest.json`](https://developer.mozilla.org/docs/Mozilla/Add-ons/WebExtensions/Anatomy_of_a_WebExtension#manifest.json) file containing the content below. Copy the JavaScript files from the `dist` folder present in the manifest.
```
{
  ...
  "content_scripts": [
    {
      "matches": [
        "<all_urls>"
      ],
      "run_at": "document_start",
      "js": [
        "dist/chrome-browser-polyfill.js",
        "dist/single-file-frames.js",
        "dist/extension-frames.js"
      ],
      "all_frames": true,
      "match_about_blank": true
    },
    {
      "matches": [
        "<all_urls>"
      ],
      "run_at": "document_start",
      "js": [
        "dist/chrome-browser-polyfill.js",
        "dist/single-file-bootstrap.js",
        "dist/extension-core.js",
        "dist/single-file.js"
      ],
      "all_frames": false
    }
  ],
  "background": {
    "page": "background.html",
    "persistent": false
  },
  "web_accessible_resources": [
    "dist/web/hooks/hooks-web.js",
    "dist/web/hooks/hooks-frames-web.js"
  ],
  "permissions": [
    "activeTab",
    "<all_urls>"
  ]
}
```

2. Create a `background.html` file or insert in your background page the scripts below.
```
<script src="/dist/chrome-browser-polyfill.js"></script>
<script type="module" src="/extension/lib/single-file/fetch/bg/fetch.js"></script>
<script type="module" src="/extension/lib/single-file/frame-tree/bg/frame-tree.js"></script>
<script type="module" src="/extension/lib/single-file/lazy/bg/lazy-timeout.js"></script>
```

3. Capture the page by executing the code below in the [content script](https://developer.mozilla.org/docs/Mozilla/Add-ons/WebExtensions/Content_scripts) of the tab where SingleFile has been injected.
```
const { content, title, filename } = await extension.getPageData({
  removeHiddenElements: true,
  removeUnusedStyles: true,
  removeUnusedFonts: true,
  removeImports: true,
  removeScripts: true,
  compressHTML: true,
  removeAudioSrc: true,
  removeVideoSrc: true,
  removeAlternativeFonts: true,
  removeAlternativeMedias: true,
  removeAlternativeImages: true,
  groupDuplicateImages: true
});
```
 * arguments
    - `options` is an object containing the options to pass to SingleFile.
 * return
    - A promise which is resolved to an object containing the following properties: 
      * `content`: HTML content of the page
      * `title`: tile of the page
      * `filename`: filename (if the option `filenameTemplate` is defined)

4. Notes
 * If your project already includes a polyfill of the [API for WebExtensions](https://developer.mozilla.org/docs/Mozilla/Add-ons/WebExtensions/API) for Chromium-based browsers then you can omit the `dist/chrome-browser-polyfill.js` scripts in the `manifest.json` file.