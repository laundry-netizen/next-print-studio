# Next Print Studio: what we protect, and from whom

Source: `index.html`. It is a single page with no server, no sign-in and no database, so the risk today is low.

## What matters most
1. **Customer details typed at checkout,** once the page is used for real.
2. **The code loaded from unpkg.com.** Whoever controls that code controls this page. React is pinned to version 18, but the Babel file has no version at all.

## Fixed rules
- Before it goes live: pin or host those three files ourselves, and decide where orders and customer details go.
- No key or password may ever go in this file. Everything in it can be read by any visitor.
- No commit, push or publish without the owner's yes.

## Not a threat, so do not slow down for it
- Prices and product pictures.
- Trying things out on this PC.

Written 26 Dec 2026 from the files named above. If this page and the code disagree, tell the owner; do not guess.
