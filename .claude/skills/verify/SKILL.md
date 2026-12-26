---
name: verify
description: Check a Next Print Studio change by opening the page on this PC and walking through pick, design, cart and checkout, then trying to break it. Use before saying a change works, and before any commit.
---

# Verify a Next Print Studio change

1. **Serve the page:** `py -3.12 -m http.server 4196 --bind 127.0.0.1` in the background, from the repo folder. If the port is busy, pick another. It needs internet, because React and Babel load from unpkg.com.
2. **Open** `http://127.0.0.1:4196/`. The loading screen must go away and the studio must appear. Check the console for errors. A Babel "in-browser transformer" warning is normal.
   If it stays on "Loading Print Studio..." with "Cannot use import statement outside a module", Babel 8 has been loaded: `index.html` asks for the newest version. That is a real fault in the app, so report it. To check the rest anyway, serve a scratch copy (outside the repo) that loads `@babel/standalone@7`, and say that you did.
3. **Walk through it:** pick a product, add text, change the quantity (the price per piece should change), add to cart, open the cart, go to checkout. Check that quantity times unit price equals the line, and that the lines equal the total.
4. **Try to break it:** go below the minimum quantity and across each price step (24 to 25 pieces, 99 to 100), using the plus and minus buttons, since a number cannot be typed; very long text; Arabic text; Place Order with an empty form; 390 px wide.
5. **Do not** press the WhatsApp button: it goes to a placeholder number.
6. **Stop the server you started,** and report what you ran, what it showed and what you did not check.
