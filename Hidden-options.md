Some options can be changed only by exporting the settings and editing the JSON file in a text editor. Here is the list of these options with a short description.

- `loadDeferredImagesBlockCookies`: block access to `document.cookie` when loading deferred images (boolean)
- `loadDeferredImagesBlockStorage`: block access to `localStorage` when loading deferred images (boolean)
- `filenameMaxLength`: maximum length of the filename in bytes (number)
- `filenameReplacedCharacters`: array of invalid characters to replace in the filename (array of string)
- `filenameReplacementCharacter`: replacement character used for the filename (string)
- `tabMenuEnabled`: display an entry for SingleFile in the context menu of tabs (boolean)
- `logsEnabled`: display the logs at the bottom left when processing a page (boolean)
- `progressBarEnabled`: display the progress bar at the top when processing a page (boolean)
- `resolveFragmentIdentifierURLs`: resolve URLs of inner links having fragment identifiers (boolean)
- `userScriptEnabled`: enable the API used in user scripts (boolean)
- `maxParallelWorkers`: maximum number of tabs being processed by SingleFile when saving multiple tabs simultaneously (number)
- `forceWebAuthFlow`: use the web authentication instead of the authentication integrated into the browser to connect to Google Drive (boolean)