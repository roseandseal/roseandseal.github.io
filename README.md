# Rose & Seal

The store at https://roseandseal.github.io. Plain HTML, with nothing to build or install.

| File | What it is |
| --- | --- |
| `index.html` | The store: home page, order form and settings |
| `card.html` | The card, as shown in the demo and the live preview |
| `privacy.html` | Update this before taking real orders |
| `share.jpg` | The picture shown when someone shares the link |

## Opening for orders

At the top of `index.html`, fill in `orderUrl` (a form service that accepts file uploads) and `payLink` (a Stripe Payment Link for the same price). The preview notices disappear once both are set. Orders are sent just before payment, so match each order number to a Stripe payment before making the card.

## Never put these in this repository

Everything here is public. Keep order files, customers' photos and recordings, finished cards, passwords and secret keys out of it.
