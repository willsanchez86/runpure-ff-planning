# ADR-0030: Build frontend overlays on the browser's native dialog and popover

**Status:** Accepted
**Date:** 2026-11-29
**Implementation started:** 2026-11-29 (dated to the first implementing commit; added under the owner's standing authorization of 2026-11-17, reviewed in the planning PR)
**Deciders:** William Sanchez

## Context

The frontend ([ADR-0002](ADR-0002-build-the-phase-1-web-app-with-nextjs.md), Next.js 16 with React 19) has three kinds of overlay: modal panels (the player card, Compare, Columns & filters), drop-down menus (the account menu; the Scoring, Range, More and ⋯ controls on the Players screen) and, since 2026-11-29, an info tip on the game log's WOPR header.

An audit of `runpure-ff-frontend` on 2026-11-29 found the overlays built by hand on the page's DOM:

- `Modal.tsx` attached a `document` keydown listener, trapped focus by searching the panel with `querySelector`, and locked page scrolling by writing `document.body.style.overflow`.
- `TopBar.tsx` and `ControlStrip.tsx` attached `document` mousedown and keydown listeners to close their menus on an outside click or Escape.
- Every overlay was placed with its own `z-index`.

The browser provides these behaviours natively:

- **The modal `<dialog>`:** opening with `showModal()` moves focus in, makes the rest of the page inert, closes on Escape, returns focus to the opener when closed, and draws the dialog in the top layer.
- **The `popover` attribute:** a button with `popovertarget` opens and closes it without script; the browser closes it on Escape or an outside click and draws it in the top layer.
- **CSS anchor positioning:** places a popover next to its button. Support reached every major browser when Firefox 147 enabled it by default (January 2026).

React 19's type definitions include the `popover` and `popoverTarget` props.

## Decision

**Frontend overlays are built on the browser's native features: the modal `<dialog>` for modals, and the `popover` attribute with CSS anchor positioning for menus and info tips; never on `document` event listeners, DOM queries, hand-written focus traps or `document.body.style` writes.**

- **Modals:** a `<dialog>` opened with `showModal()`. That single call, made from a React effect through a ref, is the one imperative step, because a dialog cannot be opened as a modal any other way. Escape arrives as the dialog's `cancel` event and a backdrop click as a click on the dialog element; both are handled with React event props. CSS (`html:has(dialog:modal)`) stops the page behind from scrolling.
- **Menus and info tips:** a `popover="auto"` element opened by its button's `popoverTarget`, placed with CSS anchor positioning. Opening, closing on Escape and closing on an outside click are left to the browser.
- **Hover and focus previews** (the info tip): CSS only.
- **Interaction code** uses React state and React event props only.

## Options Considered

### Option A — Native `<dialog>`, `popover` and CSS anchor positioning (chosen)
| Dimension | Assessment |
|---|---|
| Reliance on DOM scripting | None, apart from the one `showModal()` call |
| Focus, Escape, outside click | Provided by the browser, the same way in every current browser |
| Stacking | The browser's top layer; no `z-index` contests with sticky headers or parents |
| iPhone scrolling behind a modal | Handled by the inert page and the CSS scroll stop, not by a `body` style that Safari ignores |
| Code to maintain | Less: the focus trap and the outside-click handling are gone |
| Testability | The test environment (jsdom) has no real `<dialog>` or popover, so focus trapping and light dismiss are checked by hand in a browser; tests cover the wiring |

### Option B — Keep the hand-built overlays (rejected)
`document` listeners, a `querySelector` focus trap and a `body` scroll lock. Rejected by the project owner: interactions must not rely on DOM scripting where the platform provides the behaviour.

### Option C — React state with focus and blur handlers, no popover
The first version of the WOPR info tip (2026-11-29) closed on blur. Replaced during implementation: Safari does not focus a button when it is clicked, so a tip opened by a click there never received the blur that closes it.

## Consequences

**Binding constraints:** new overlays (modals, menus, popovers, tooltips) use `<dialog>` or `popover`. No `document` or `window` event listeners, `querySelector` or `querySelectorAll`, or `document.body.style` writes are added for interaction handling. An imperative browser call is allowed only where no declarative form exists (today, `showModal()` and `close()`), made through a React ref.

**Easier:**
- Accessibility behaviour (focus moved in and returned, the inert background, Escape) comes from the browser.
- Overlays no longer compete on `z-index`.
- Less code to maintain and test.

**Harder / to revisit:**
- The test environment cannot exercise focus trapping or light dismiss, so those are checked by hand in a browser. Test setup stubs `showModal()` and `close()`.
- CSS anchor positioning is newly available everywhere (since January 2026); an older browser shows a popover in its default position, centred in the window.
- Revisit if a later browser feature gives a declarative way to open a modal dialog (it would remove the remaining `showModal()` call), or if a required overlay behaviour can't be expressed with `<dialog>` or `popover`.

## Relationship to other decisions

- **Depends on** [ADR-0002](ADR-0002-build-the-phase-1-web-app-with-nextjs.md): the overlays are React components in the Next.js app.
- **Consistent with** [ADR-0018](ADR-0018-style-the-frontend-with-css-modules-over-the-shared-design-tokens.md): placement and the scroll stop are CSS Modules and global CSS over the design tokens, with no runtime styling library.

## Sources

- [web.dev: New to the web platform in January 2026](https://web.dev/blog/web-platform-01-2026), [MDN: Firefox 147 release notes for developers](https://developer.mozilla.org/en-US/Firefox/Releases/147) and [Can I use: CSS Anchor Positioning](https://caniuse.com/css-anchor-positioning): anchor positioning enabled by default in Firefox 147 and available in every major browser (search results reviewed 2026-11-29).
- The Next.js 16 documentation bundled with the frontend (`node_modules/next/dist/docs/`): file conventions and routing, read 2026-11-29.
