With the options enabled by default, all these transformations are applied to the saved pages (and embedded frames):

- CSS: Unused declarations and styles are removed from the page. This is done by computing the cascade, identifying rules and styles that are not applied (cf. `css-rules-matcher.js`) and removing them (cf. `css-rules-minifier.js`).
- CSS: Style sheets are minified before saving the page (cf. `css-minifier.js`) by using a slightly modified version of [UglifyCSS](https://github.com/fmarcia/UglifyCSS).
- CSS: Unused fonts are removed from the page (cf. `css-fonts-minifier.js`).
- CSS: All style sheets for medias other than "screen" and "all" are removed from the page (cf. `css-medias-minifier.js`).
- HTML: Optional tags are removed from the page and the use of quotation marks for attributes is optimized in order to avoid escaping them (cf. `html-serializer.js`).
- HTML: Empty attributes are removed, boolean attributes are minified, unneeded white spaces in text nodes are removed, 
sibling style (and script) tags found in the head tag are grouped together (cf. `html-minifier.js`)
- HTML: Hidden elements are removed from the page (cf. `single-file-core.js`).
- HTML: source tags and srcset attributes are removed from the page (cf. `html-alt-images.js`)
- HTML & CSS: images with the same URL are grouped together by using CSS custom properties (cf. `single-file-core.js`).

All the files referenced in this page are located into `lib/single-file`.