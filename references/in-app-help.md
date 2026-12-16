# In-app help

Practice demos: the user presses through pictures of the product, filled with made-up data, and nothing reaches the server. Use this when users need to learn a task (sign up, approve, refund) from inside the product.

## Why demos, not tours on the live page

A tour that highlights elements on the user's own page depends on what that page happens to hold (no pending item, a closed window, another role), and one press can do the real thing. It also reads as a tooltip, not as learning by doing. Use a live-page tour only when the user asks for one after hearing this.

## Agree before building

- Which roles and which tasks come first. Write them as the user would ("how do I get a refund"), and check each against the code: where the product works differently from the request, the help follows the product.
- Which pages offer which demos. A page with no demo yet can show one short sentence about what it is for.
- Prototype one demo end to end and let the user try it before capturing the rest.

## What the user sees

- A floating **?** button on every page, stacked under drawers, sidebars and sticky action bars so it covers none of their buttons. It lists the demos for the current page and the visitor's role, and links to a help page with all of them, grouped by role, each with a thumbnail.
- A player in a modal dialog, labelled as a demo: the picture, a spot to press, a pointer that glides to it, the step's title and one or two sentences, progress, Back, and Next on steps that are only read. Pressing the spot moves to the next picture.
- Phone and desktop get their own pictures. Respect reduced motion, close on Escape, move focus with the step.
- Load the player, words and manifest only when asked, since the button is on every page.

## Pieces

| Piece | Holds |
| --- | --- |
| Words file (one per locale) | Demo titles and step text keyed by step. Reuse button and status labels from the product's messages so they cannot drift |
| Demo list | Demo id, audience, which paths offer it |
| Capture script (browser test, skipped unless an env var is set) | Runs the real product and writes the pictures |
| Manifest (generated) | Per demo and screen size: step key, image URL, spot in percent, look-only flag |

## Capture script

One test per viewport walks the whole story in order (register, approve, sign in, request, decide), so each screen has real state behind it.

- Give the capture a test database of its own, emptied at the start of each run, so nothing other tests made reaches a picture and nothing needs restoring. Test runners may start the servers before the test setup, so create and migrate that database in the server's start command.
- Seed a made-up organisation, people and records in it. Draw faces instead of using photos.
- Before each picture: hide the help button and scrollbar, mask what a picture must never show (prices for signed-in users, personal data), and replace the test host name with the real one. Keep masking with a `MutationObserver`: a list that reloads after a debounced search draws the values again. Assert after the screenshot that they are still hidden.
- Scroll the target to the middle, then record its box as percentages of the viewport. Pick a target smaller than the screen.
- Wait for third-party widgets (sign-in buttons, maps) to draw, and close anything that opens by itself when the step is "open it".
- Find targets by stable attributes such as `data-tour="name"` or existing ids, not by styling classes where a mark will do.
- Save WebP (a blank page's canvas encodes it in Chromium, no image library), put a content hash in each URL (then serve them with a long, immutable cache header), and delete stale files. Make card thumbnails small, one fixed size, each cropped from the top edge of a named panel: a crop centred on the press spot slices headings.
- With more than one locale, capture each one; the pictures contain text and direction.

**Look at every picture before shipping**, on a contact sheet with the spots drawn on it. Expect blank widgets, targets cut off, and real layout bugs in the product at phone width.

## Keep it true

Add to the repository instructions: a change to what a user sees or does updates the help words and re-runs the capture in the same commit.

Guard tests:

- every demo has pictures for every screen size and locale, step keys match the words, and the files exist;
- every mark the capture script uses still exists in the source;
- in the browser, a demo runs to its end at phone and desktop width, each picture loads, the spot stays on screen, and no non-GET request is sent.

Tests catch a missing mark, not stale wording or an old picture; the rule above covers those.
