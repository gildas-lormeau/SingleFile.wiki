Pages like ChatGPT, Perplexity or DeepSeek do not keep the whole conversation in the page. They remove the messages that are scrolled out of view, and they add them back when you scroll to them again. This technique is called virtualization.

SingleFile saves the page as it is. The messages that are not in the page cannot be saved. This is why the saved page is blank where these messages were, and why the result changes depending on where you scrolled before saving.

This is not something SingleFile can fix on its own. The missing messages are not hidden, they no longer exist in the page. Bringing them back means interacting with the site itself.

## Solution without a user script

Make the window tall enough to display the whole conversation. The site then keeps all the messages in the page.

 * With the extension, zoom out with `Ctrl` `-` (or `Cmd` `-` on macOS) until the whole conversation is visible, then save the page.
 * With the CLI, use the options `--browser-device-width` and `--browser-device-height`, for example `--browser-device-height=60000`.

Be careful, a value that is too small is not a partial solution. It saves a different part of the conversation, and it can drop messages that would have been saved otherwise. The value must be large enough for the whole conversation. Count around 1500 pixels per message.

This solution also works on the pages which scroll the whole window, like a discussion thread on X. Increase the height until the number of saved messages stops growing. On a thread of 252 replies, I saved 19 replies with the default window, 141 with `--browser-device-height=4000`, 249 with `8000` and 252 with `16000`. The file was 7.6 MB with `8000`.

## Solution with a user script

This script expands the scrollable areas of the page just before saving it, waits for the site to display all the content, and restores the page afterwards. It is not written for a particular website.

It only helps when the conversation is displayed in a scrollable area inside the page, which is the case of ChatGPT and DeepSeek. It does nothing on a page which scrolls the whole window, like X or Instagram. On these pages, the height of the window is the only thing that matters, and a user script cannot change it. Use the solution above instead.

Here are the results I measured, with the same page saved twice, and the number of messages counted in the saved file.

| page | without the script | with the script |
|---|---|---|
| ChatGPT conversation of 42 messages | 5 | 42 |
| DeepSeek conversation of 14 messages | 3 | 14 |
| X profile timeline | 9 | 9 |

See [How to execute a user script before a page is saved](How-to-execute-a-user-script-before-a-page-is-saved) to install it.

```js
// ==UserScript==
// @name         Expand virtualized lists
// @namespace    https://github.com/gildas-lormeau/SingleFile
// @version      1.0
// @description  [SingleFile] Expand scrollable areas to save conversations and lists entirely
// @author       Gildas Lormeau
// @match        *://*/*
// @grant        none
// ==/UserScript==


(() => {

  const MOUNT_DELAY = 500;
  const STABLE_ROUNDS = 4;
  const HEIGHT_INCREMENT = 40000;
  const MAX_HEIGHT = 400000;
  const MAX_DURATION = 60000;
  const MIN_SCROLL_OVERFLOW = 100;

  const savedStyles = new Map();
  dispatchEvent(new CustomEvent("single-file-user-script-init"));

  addEventListener("single-file-on-before-capture-request", event => {
    event.preventDefault();
    expandAll()
      .catch(() => restore())
      .finally(() => dispatchEvent(new CustomEvent("single-file-on-before-capture-response")));
  });

  addEventListener("single-file-on-after-capture-request", () => restore());

  async function expandAll() {
    const deadline = Date.now() + MAX_DURATION;
    let height = HEIGHT_INCREMENT;
    let stableRounds = 0;
    let previousCount = -1;
    while (stableRounds < STABLE_ROUNDS && Date.now() < deadline) {
      findScrollers().forEach(element => expand(element, height));
      await settle();
      const count = document.querySelectorAll("*").length;
      if (count == previousCount) {
        stableRounds++;
      } else {
        stableRounds = 0;
        height = Math.min(height + HEIGHT_INCREMENT, MAX_HEIGHT);
      }
      previousCount = count;
    }
  }

  function findScrollers() {
    return Array.from(document.querySelectorAll("*")).filter(element => {
      if (savedStyles.has(element)) {
        return true;
      }
      if (element == document.documentElement || element == document.body) {
        return false;
      }
      const style = getComputedStyle(element);
      return (style.overflowY == "auto" || style.overflowY == "scroll") &&
        element.scrollHeight > element.clientHeight + MIN_SCROLL_OVERFLOW;
    });
  }

  function expand(element, height) {
    if (!savedStyles.has(element)) {
      savedStyles.set(element, element.getAttribute("style"));
    }
    element.style.setProperty("height", height + "px", "important");
    element.style.setProperty("min-height", height + "px", "important");
    element.style.setProperty("max-height", "none", "important");
    element.scrollTop = 0;
  }

  function restore() {
    savedStyles.forEach((style, element) => {
      if (style == null) {
        element.removeAttribute("style");
      } else {
        element.setAttribute("style", style);
      }
    });
    savedStyles.clear();
  }

  function settle() {
    return new Promise(resolve => requestAnimationFrame(() => requestAnimationFrame(resolve)))
      .then(() => new Promise(resolve => setTimeout(resolve, MOUNT_DELAY)));
  }

})();
```

## Notes

 * The script stops as soon as the number of elements in the page stops changing. It also stops after 60 seconds. You can raise `MAX_DURATION` for very long conversations.
 * A single wait is not enough. On a conversation of 42 messages, the messages appeared progressively, 10 then 20 then 30 then 40 then 42, over about ten rounds.
 * The script expands every scrollable area it finds, not only the conversation. On a page with an infinite list, it will keep loading content until the timeout is reached.
 * The styles are restored when the page is processed. The page is left in the state it had before saving.
 * A conversation and a thread have an end, an infinite list does not. On a discussion thread, the number of saved messages stops growing and the file stays reasonable. On a timeline, the site keeps loading as long as the window is tall. Saving a profile timeline on X with `--browser-device-height=60000` produced 683 messages in a file of 71 MB, which is difficult to open. Increase the height progressively instead of using a very large value directly.
