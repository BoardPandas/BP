---
concern: design-systems
tech: [javascript, typescript, css, playwright, vitest]
priority: recommended
applies-to: [javascript, typescript, react]
---
# One typed picker: pure markup, a controller that picks menu or sheet, async sources

## PATTERN
Every "choose one of these" control on a site (a person, an owner, a deck, a filter value) is
one component split in two:

- **A markup module** (pure functions returning HTML, with no browser globals and no imports
  that read `window` at load). It renders a key button that shows the label and the current
  value, a hidden input carrying the value, and, when the list opens, a filter field that is
  always visible plus option rows. A row can be disabled with a visible reason. Remote lists
  say "Type to search".
- **A controller**, `mountPicker(root, { sources, debounceMs })`, which delegates clicks on
  `root`. It opens an anchored menu on a fine-pointer desktop and a bottom sheet below the phone
  breakpoint. Each picker id maps to a source: a function `(query) => Promise<Option[]>`, local
  or server-backed. Calls are debounced. Loading, empty and error states are truthful, and the
  error state has a Retry. On choice it writes the hidden input and dispatches a bubbling
  `change`, so page code listens with ordinary form events. It returns `{ unmount, close }`.

The page keeps its own state: the chosen value lives in the hidden input, and a source keeps
the selected option known even when a new search no longer returns it.

## WHY
- One keyboard, focus and announcement contract instead of a native select here, a chip list
  there and a hand-rolled combobox somewhere else. An audit then covers every picker at once.
- Splitting markup from controller keeps the pure page modules testable in a Node test
  environment. A markup module that imports the controller (and through it a sheet helper that
  reads `window`) fails every Node test with `window is not defined`.
- Menu or sheet is decided in one place, so no page ships a desktop popover that can't be used
  on a phone.
- A bubbling `change` on a hidden input means the forms, the serialisers and "is the form
  valid" code need no picker-specific wiring.
- Async sources with the selected value kept mean a server search can narrow the list without
  making the current choice disappear.

## EXAMPLE
```js
// picker-html.js: pure markup
export function pickerKeyHtml({ id, label, value = "", valueLabel, remote, inputAttrs = "" }) {
  return `<span class="tp" data-picker="${id}" ${remote ? "data-remote" : ""}>
    <button class="btn tp-key" type="button" aria-haspopup="listbox" aria-expanded="false"
      aria-label="${label}: ${valueLabel}"><span class="tp-k">${label}</span>
      <span class="tp-v">${valueLabel}</span><span aria-hidden="true">▾</span></button>
    <input type="hidden" data-picker-value value="${value}" ${inputAttrs}></span>`;
}

// picker.js: controller
import { openSheet } from "./sheet.js";
import { anchoredMenu } from "./anchored-menu.js";
export { pickerKeyHtml } from "./picker-html.js";
export function mountPicker(root, { sources = {}, debounceMs = 200 } = {}) { /* ... */ }

// a page
const picker = mountPicker(host, {
  sources: { "deck": async (q) => toOptions(await api.candidates(q)) },
});
host.addEventListener("change", (e) => { if (e.target.name === "deckSlug") syncForm(); });
// on teardown: picker.unmount();
```

Option shape: `{ value, label, disabled?, reason?, count?, group? }`.

## CHECK
How to verify if a repo already follows this:
- [ ] There is one picker component, and pages do not hand-roll comboboxes or one-off chip lists for choosing a value
- [ ] Its markup module imports nothing that reads browser globals at load, and Node-environment tests import it
- [ ] Below the phone breakpoint the list opens as a bottom sheet, and on desktop as an anchored menu
- [ ] The filter field is always visible once the list is open, and remote lists search the server with a debounce
- [ ] Loading, empty and error-with-retry states exist and are announced (`role="status"`)
- [ ] Choosing writes a hidden input and dispatches a bubbling `change`
- [ ] A selected value stays shown when a later search leaves it out
- [ ] Browser checks drive the picker as a person does (open the key, type, choose), not by setting the hidden input

## IMPLEMENT
Steps to adopt this in a repo that doesn't have it:
1. List every place a value is chosen from a list. Note which lists are local, which are server-backed, and which need disabled rows with reasons.
2. Write the markup module first, with unit tests in the Node environment: the key, the rows, the filter field, the states.
3. Write the controller on top of the repo's existing anchored-menu and sheet helpers (find them first, do not hand-roll positioning), with a happy-dom test for open, filter, choose, Escape, retry and unmount.
4. Migrate one page, update its browser checks to open the key and choose a row, then migrate the rest page by page.
5. If the repo keeps an inventory of searchable controls or select call sites, register the picker there with an anchor in the markup module.

## NOTES
- Give the controller's classes their own prefix. A short generic class (`.pick`) is likely
  already taken somewhere in a large stylesheet.
- In browser tests with a held fake clock, advance the clock after a choice: the menu's close
  and focus return run on timers, and keystrokes typed before they fire land on the key.
- Keep native `<select>` for short fixed lists inside dense forms where a segmented control
  doesn't fit. This pattern is for lists that need search, disabled reasons or counts.
