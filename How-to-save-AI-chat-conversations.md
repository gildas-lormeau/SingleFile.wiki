Pages like ChatGPT, Perplexity or DeepSeek do not keep the whole conversation in the page. They remove the messages that are scrolled out of view, and they add them back when you scroll to them again. This technique is called virtualization.

SingleFile saves the page as it is. The messages that are not in the page cannot be saved. This is why the saved page is blank where these messages were, and why the result changes depending on where you scrolled before saving.

This is not something SingleFile can fix on its own. The missing messages are not hidden, they no longer exist in the page. Bringing them back means interacting with the site itself.

The solutions with a user script need one setting. In the extension, the user script API is disabled by default. Open the options page and click the icon next to the title to open the `Options editor`. If two icons are displayed, the editor is the second one. Replace `"userScriptEnabled": false` with `"userScriptEnabled": true`, then click `Save`. You also need an extension to store and run the scripts, search "user script" on the store of your browser. With the CLI there is nothing to enable, pass the script with the option `--browser-script`.

## Solution without a user script

Make the window tall enough to display the whole conversation. The site then keeps all the messages in the page.

 * With the extension, zoom out with `Ctrl` `-` (or `Cmd` `-` on macOS) until the whole conversation is visible, then save the page.
 * With the CLI, use the options `--browser-device-width` and `--browser-device-height`, for example `--browser-device-height=60000`.

Be careful, a value that is too small is not a partial solution. It saves a different part of the conversation, and it can drop messages that would have been saved otherwise. The value must be large enough for the whole conversation. Count around 1500 pixels per message.

This solution also works on the pages which scroll the whole window, like a discussion thread on X. Increase the height until the number of saved messages stops growing. On a thread of 252 replies, I saved 19 replies with the default window, 141 with `--browser-device-height=4000`, 249 with `8000` and 252 with `16000`. The file was 7.6 MB with `8000`.

## Solution with a user script

This script expands the scrollable areas of the page just before saving it and waits for the site to display all the content. It then reduces each area to the height of its content, so that the saved page scrolls like a normal page and has no blank space at the end. It restores the page afterwards. It is not written for a particular website.

It only helps when the conversation is displayed in a scrollable area inside the page, which is the case of ChatGPT and DeepSeek. It does nothing on a page which scrolls the whole window, like X. For these pages, see the second script below.

Here are the results I measured, with the same page saved twice, and the number of messages counted in the saved file.

| page | without the script | with the script |
|---|---|---|
| ChatGPT conversation of 10 long answers | 3 | 10 |
| DeepSeek conversation of 13 answers | 2 | 13 |
| X profile timeline | 9 | 9 |

The ChatGPT and DeepSeek results were measured in December 2026. Update the script if you installed an older version, the current version is 1.2. With the version 1.1, all the messages are in the saved ChatGPT page, but only the first screen is displayed, and the mouse wheel does not always scroll the saved page. With the version 1.0, only the first messages of a ChatGPT conversation are saved, and the saved DeepSeek page cannot be scrolled past the first screen.

See [How to execute a user script before a page is saved](How-to-execute-a-user-script-before-a-page-is-saved) to install it.

```js
// ==UserScript==
// @name         Expand virtualized lists
// @namespace    https://github.com/gildas-lormeau/SingleFile
// @version      1.2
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
    Array.from(savedStyles.keys()).forEach(element => fit(element));
    await settle();
  }

  function findScrollers() {
    const candidates = Array.from(document.querySelectorAll("*")).filter(element => {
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
    return candidates.filter(element => !candidates.some(other => other != element && other.contains(element)));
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

  function fit(element) {
    const expandedHeight = element.style.getPropertyValue("height");
    element.style.setProperty("overscroll-behavior", "auto", "important");
    element.style.setProperty("overflow", "clip", "important");
    element.style.setProperty("height", "0px", "important");
    element.style.setProperty("min-height", "0px", "important");
    const contentHeight = Math.min(element.scrollHeight, getFlowHeight(element) || Infinity);
    const height = contentHeight > 0 ? contentHeight + "px" : expandedHeight;
    element.style.setProperty("height", height, "important");
    element.style.setProperty("min-height", height, "important");
    for (let ancestor = element.parentElement; ancestor; ancestor = ancestor.parentElement) {
      const style = getComputedStyle(ancestor);
      const clipsOverflow = style.overflowY == "hidden" || style.overflowY == "clip";
      const clipsPath = style.clipPath != "none";
      const clipsPaint = /paint|strict|content/.test(style.contain);
      if ((clipsOverflow || clipsPath || clipsPaint) && !savedStyles.has(ancestor)) {
        savedStyles.set(ancestor, ancestor.getAttribute("style"));
      }
      if (clipsOverflow) {
        ancestor.style.setProperty("overflow", "visible", "important");
      }
      if (clipsPath) {
        ancestor.style.setProperty("clip-path", "none", "important");
      }
      if (clipsPaint) {
        ancestor.style.setProperty("contain", "none", "important");
      }
    }
  }

  function getFlowHeight(element) {
    const top = element.getBoundingClientRect().top - element.scrollTop;
    let bottom = top;
    const visit = parent => {
      for (const child of parent.children) {
        const style = getComputedStyle(child);
        if (style.position != "absolute" && style.position != "fixed") {
          bottom = Math.max(bottom, child.getBoundingClientRect().bottom);
          if (style.overflowY == "visible") {
            visit(child);
          }
        }
      }
    };
    visit(element);
    return Math.ceil(bottom - top + parseFloat(getComputedStyle(element).paddingBottom));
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

## Solution with a bookmarklet

A bookmarklet is a bookmark which contains a script. It runs the same code as the user script above when you click it. It does not need an extension to run user scripts, and the option `userScriptEnabled` can stay disabled.

Create a new bookmark in the bookmarks bar of your browser, and paste the line below as its URL.

```
javascript:(()=>{const MOUNT_DELAY=500;const STABLE_ROUNDS=4;const HEIGHT_INCREMENT=4e4;const MAX_HEIGHT=4e5;const MAX_DURATION=6e4;const MIN_SCROLL_OVERFLOW=100;const STATE_PROPERTY='_singleFile_expandedLists';const BADGE_TEXT='Expanding the page, please wait';const BADGE_STYLE='position:fixed;top:8px;right:8px;z-index:2147483647;padding:8px 12px;background:#222;color:#fff;font:14px sans-serif;border-radius:4px';const state=globalThis[STATE_PROPERTY];if(state){if(!state.running){restore(state.savedStyles);delete globalThis[STATE_PROPERTY]}return}const savedStyles=new Map;const newState=globalThis[STATE_PROPERTY]={savedStyles:savedStyles,running:true};const badge=document.createElement('div');badge.textContent=BADGE_TEXT;badge.setAttribute('style',BADGE_STYLE);document.documentElement.appendChild(badge);expandAll().catch(()=>{restore(savedStyles);delete globalThis[STATE_PROPERTY]}).finally(()=>{newState.running=false;badge.remove()});async function expandAll(){const deadline=Date.now()+MAX_DURATION;let height=HEIGHT_INCREMENT;let stableRounds=0;let previousCount=-1;while(stableRounds<STABLE_ROUNDS&&Date.now()<deadline){findScrollers().forEach(element=>expand(element,height));await settle();const count=document.querySelectorAll('*').length;if(count==previousCount){stableRounds++}else{stableRounds=0;height=Math.min(height+HEIGHT_INCREMENT,MAX_HEIGHT)}previousCount=count}Array.from(savedStyles.keys()).forEach(element=>fit(element));await settle()}function findScrollers(){const candidates=Array.from(document.querySelectorAll('*')).filter(element=>{if(savedStyles.has(element)){return true}if(element==document.documentElement||element==document.body){return false}const style=getComputedStyle(element);return(style.overflowY=='auto'||style.overflowY=='scroll')&&element.scrollHeight>element.clientHeight+MIN_SCROLL_OVERFLOW});return candidates.filter(element=>!candidates.some(other=>other!=element&&other.contains(element)))}function expand(element,height){if(!savedStyles.has(element)){savedStyles.set(element,element.getAttribute('style'))}element.style.setProperty('height',height+'px','important');element.style.setProperty('min-height',height+'px','important');element.style.setProperty('max-height','none','important');element.scrollTop=0}function fit(element){const expandedHeight=element.style.getPropertyValue('height');element.style.setProperty('overscroll-behavior','auto','important');element.style.setProperty('overflow','clip','important');element.style.setProperty('height','0px','important');element.style.setProperty('min-height','0px','important');const contentHeight=Math.min(element.scrollHeight,getFlowHeight(element)||Infinity);const height=contentHeight>0?contentHeight+'px':expandedHeight;element.style.setProperty('height',height,'important');element.style.setProperty('min-height',height,'important');for(let ancestor=element.parentElement;ancestor;ancestor=ancestor.parentElement){const style=getComputedStyle(ancestor);const clipsOverflow=style.overflowY=='hidden'||style.overflowY=='clip';const clipsPath=style.clipPath!='none';const clipsPaint=/paint|strict|content/.test(style.contain);if((clipsOverflow||clipsPath||clipsPaint)&&!savedStyles.has(ancestor)){savedStyles.set(ancestor,ancestor.getAttribute('style'))}if(clipsOverflow){ancestor.style.setProperty('overflow','visible','important')}if(clipsPath){ancestor.style.setProperty('clip-path','none','important')}if(clipsPaint){ancestor.style.setProperty('contain','none','important')}}}function getFlowHeight(element){const top=element.getBoundingClientRect().top-element.scrollTop;let bottom=top;const visit=parent=>{for(const child of parent.children){const style=getComputedStyle(child);if(style.position!='absolute'&&style.position!='fixed'){bottom=Math.max(bottom,child.getBoundingClientRect().bottom);if(style.overflowY=='visible'){visit(child)}}}};visit(element);return Math.ceil(bottom-top+parseFloat(getComputedStyle(element).paddingBottom))}function restore(styles){styles.forEach((style,element)=>{if(style==null){element.removeAttribute('style')}else{element.setAttribute('style',style)}});styles.clear()}function settle(){return new Promise(resolve=>requestAnimationFrame(()=>requestAnimationFrame(resolve))).then(()=>new Promise(resolve=>setTimeout(resolve,MOUNT_DELAY)))}})();
```

 1. Open the conversation and click the bookmark. A message "Expanding the page, please wait" is displayed at the top right of the page.
 2. Wait until this message disappears. It took 6 seconds on a ChatGPT conversation of 10 long answers, and 4 seconds on a DeepSeek conversation of 12 answers.
 3. Save the page with SingleFile.
 4. Click the bookmark again to restore the page.

Stay on the tab while the message is displayed. If you save the page before the message disappears, the message is saved in the page and the saved page cannot be scrolled.

Unlike the user script, the bookmarklet does nothing by itself. It does not work with the auto-save, with the batch saves or with the CLI.

## Solution with a user script, for the pages which scroll the whole window

On a page like X, the messages are not in a scrollable area, they are removed from the page while you scroll. The script below replaces the methods used by the page to remove them, scrolls to the end so that all the messages are displayed, and restores the methods afterwards.

**This script only works if it is executed in the page itself.** Install it with a user script manager, with `@grant none`. It does not work with the option `--browser-script` of the CLI, because these scripts are executed in a separate environment where the modifications are invisible to the page.

I saved a discussion thread of 252 replies on X with the default size of the window. 5 messages were saved without the script, and 129 with it.

```js
// ==UserScript==
// @name         Keep the messages removed while scrolling
// @namespace    https://github.com/gildas-lormeau/SingleFile
// @version      1.0
// @description  [SingleFile] Prevent the page from removing the messages, and scroll to display them all
// @author       Gildas Lormeau
// @match        *://x.com/*
// @grant        none
// ==/UserScript==


(() => {

  const ITEM_SELECTOR = "article";
  const SCROLL_STEP_RATIO = 0.8;
  const SCROLL_DELAY = 800;
  const STABLE_ROUNDS = 15;
  const MAX_STEPS = 600;
  const MAX_DURATION = 120000;

  const ORIGINALS_PROPERTY = "_singleFile_keptMethods";
  dispatchEvent(new CustomEvent("single-file-user-script-init"));

  addEventListener("single-file-on-before-capture-request", event => {
    event.preventDefault();
    expandPage()
      .catch(() => restore())
      .finally(() => dispatchEvent(new CustomEvent("single-file-on-before-capture-response")));
  });

  addEventListener("single-file-on-after-capture-request", () => restore());

  function isMessage(node) {
    return node && node.nodeType == 1 &&
      (node.matches(ITEM_SELECTOR) || node.querySelector(ITEM_SELECTOR));
  }

  function patch() {
    if (globalThis[ORIGINALS_PROPERTY]) {
      return;
    }
    const originals = globalThis[ORIGINALS_PROPERTY] = {
      removeChild: Node.prototype.removeChild,
      remove: Element.prototype.remove,
      replaceChild: Node.prototype.replaceChild
    };
    Node.prototype.removeChild = function (child) {
      return isMessage(child) ? child : originals.removeChild.call(this, child);
    };
    Element.prototype.remove = function () {
      if (!isMessage(this)) {
        originals.remove.call(this);
      }
    };
    Node.prototype.replaceChild = function (newChild, oldChild) {
      return isMessage(oldChild) ? oldChild : originals.replaceChild.call(this, newChild, oldChild);
    };
  }

  function restore() {
    const originals = globalThis[ORIGINALS_PROPERTY];
    if (originals) {
      Node.prototype.removeChild = originals.removeChild;
      Element.prototype.remove = originals.remove;
      Node.prototype.replaceChild = originals.replaceChild;
      delete globalThis[ORIGINALS_PROPERTY];
    }
  }

  function wait(delay) {
    return new Promise(resolve => setTimeout(resolve, delay));
  }

  async function expandPage() {
    patch();
    const deadline = Date.now() + MAX_DURATION;
    let stableRounds = 0;
    let previousCount = -1;
    scrollTo(0, 0);
    await wait(SCROLL_DELAY);
    for (let step = 0; step < MAX_STEPS && stableRounds < STABLE_ROUNDS && Date.now() < deadline; step++) {
      scrollBy(0, innerHeight * SCROLL_STEP_RATIO);
      await wait(SCROLL_DELAY);
      const count = document.querySelectorAll(ITEM_SELECTOR).length;
      stableRounds = count == previousCount ? stableRounds + 1 : 0;
      previousCount = count;
    }
    scrollTo(0, 0);
    await wait(SCROLL_DELAY);
  }

})();
```

Adapt `ITEM_SELECTOR` to the website. It must select the messages, and nothing else. Do not remove the selector to protect everything: I tried it on X and the page stopped working, only 5 messages were saved.

After the page is saved, the messages are still all displayed. Reload the page to display it normally again.

## Solution for the messages clipped to a few lines

Some sites do not remove the messages, they clip them. Google AI Mode does this with your own questions. A long question is displayed on two lines, with a button to expand it. The saved page keeps the text, but it stays clipped, and the button no longer works.

Nothing is lost here. The text is in the file. It is only hidden by CSS.

This script removes the clipping just before the page is saved, and restores it afterwards. Unlike the script above, it works with the option `--browser-script` of the CLI.

I measured it on a Google AI Mode conversation of ten questions. Two of them were clipped to two lines. With the script they are displayed in full, on four and six lines. Nothing else in the page moves.

See [How to execute a user script before a page is saved](How-to-execute-a-user-script-before-a-page-is-saved) to install it.

```js
// ==UserScript==
// @name         Expand the clipped messages
// @namespace    https://github.com/gildas-lormeau/SingleFile
// @version      1.0
// @description  [SingleFile] Display in full the text that the page clips to a few lines
// @author       Gildas Lormeau
// @match        *://*/*
// @grant        none
// ==/UserScript==


(() => {

  const SELECTOR = "*";

  const savedStyles = new Map();
  dispatchEvent(new CustomEvent("single-file-user-script-init"));

  addEventListener("single-file-on-before-capture-request", () => expand());

  addEventListener("single-file-on-after-capture-request", () => restore());

  function expand() {
    document.querySelectorAll(SELECTOR).forEach(element => {
      if (getComputedStyle(element).webkitLineClamp != "none") {
        savedStyles.set(element, element.getAttribute("style"));
        element.style.setProperty("-webkit-line-clamp", "unset", "important");
        element.style.setProperty("display", "block", "important");
        element.style.setProperty("overflow", "visible", "important");
      }
    });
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

})();
```

The script removes the clipping everywhere in the page, not only on the messages. On a page with a grid of cards, the titles clipped to two lines become longer, and the layout can move. Change `SELECTOR` to limit it to the part of the page you want.

### Google Gemini

Google Gemini also folds your long prompts, with an "Expand" button. The script above does not work there. Gemini does not clip the text to a number of lines, it limits the height of the prompt and hides what overflows, when the prompt has the class `collapsed`. The script below removes this class just before the page is saved, and adds it back afterwards. It works with the option `--browser-script` of the CLI too.

I measured it on a saved Gemini conversation. The folded prompt was 96 pixels high. Without the class, it is displayed in full, on 1320 pixels. The script above did not find any element to expand in this page.

Gemini loads the oldest messages when you scroll up. Scroll to the top of the conversation before saving it (see [#2000](https://github.com/gildas-lormeau/SingleFile/issues/2000)).

```js
// ==UserScript==
// @name         Expand Gemini prompts
// @namespace    https://github.com/gildas-lormeau/SingleFile
// @version      1.0
// @description  [SingleFile] Expand the folded prompts of a Gemini conversation
// @author       Gildas Lormeau
// @match        https://gemini.google.com/*
// @noframes
// @grant        none
// ==/UserScript==


(() => {

  const FOLDED_CLASS_NAME = "collapsed";
  const expandedElements = [];
  dispatchEvent(new CustomEvent("single-file-user-script-init"));

  addEventListener("single-file-on-before-capture-request", () => {
    document.querySelectorAll(".query-text." + FOLDED_CLASS_NAME).forEach(element => {
      element.classList.remove(FOLDED_CLASS_NAME);
      expandedElements.push(element);
    });
  });

  addEventListener("single-file-on-after-capture-request", () => {
    expandedElements.forEach(element => element.classList.add(FOLDED_CLASS_NAME));
    expandedElements.length = 0;
  });

})();
```

## Solution with another extension, for ChatGPT only

[Llaquet Single File](https://github.com/AlfredoLlaquet/Llaquet-Single-File) is an extension based on SingleFile and developed by Alfredo Llaquet-Alsina. It scrolls the ChatGPT conversation from the beginning and copies each message while it is displayed. It does not need a user script. It can also save several conversations in a row.

It is available for Firefox and Chrome. It is not published on the stores, see its [README](https://github.com/AlfredoLlaquet/Llaquet-Single-File#readme) to install it. In Firefox, it must be loaded again after each restart.

## Notes

 * The script stops as soon as the number of elements in the page stops changing. It also stops after 60 seconds. You can raise `MAX_DURATION` for very long conversations.
 * A single wait is not enough. On a conversation of 42 messages, the messages appeared progressively, 10 then 20 then 30 then 40 then 42, over about ten rounds.
 * The script expands every scrollable area which is not inside another one, not only the conversation. On a page with an infinite list, it will keep loading content until the timeout is reached.
 * A scrollable area inside a message is not expanded. It keeps its own scrollbar in the saved page.
 * In the saved page, the conversation is as tall as its content and the whole page scrolls.
 * The styles are restored when the page is processed. The page is left in the state it had before saving.
 * A conversation and a thread have an end, an infinite list does not. On a discussion thread, the number of saved messages stops growing and the file stays reasonable. On a timeline, the site keeps loading as long as the window is tall. Saving a profile timeline on X with `--browser-device-height=60000` produced 683 messages in a file of 71 MB, which is difficult to open. Increase the height progressively instead of using a very large value directly.
