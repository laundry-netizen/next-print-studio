# Next Print Studio: how the product should work

Sources: `index.html` (the whole product is this one file) and `Apps overview.md`, which lists it as a separate April 2026 experiment, not one of the live Swabi apps. The owner has recorded no product rulings for it. Ask before treating anything here as his decision.

## What the code does today
A customer picks a product, puts text or a picture on it, sees a price per piece that falls with quantity, adds it to a cart and checks out. Prices are in AED. A WhatsApp button floats on the page.

## Known gaps, seen in the code
- The WhatsApp button points to a placeholder number (`971000000000`, line 681). It must be replaced before anyone uses the page.
- The page needs unpkg.com to load. If that site is down, the page is blank.

## Not decided
Whether this goes live, who takes the orders, whether prices include VAT, and how payment works.

Written 26 Dec 2026 from the files named above. If this page and the code disagree, tell the owner; do not guess.
