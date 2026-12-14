# Coffee shop storefront

A responsive café website for browsing coffee selections and opening a cart preview. Built with HTML, CSS and vanilla JavaScript.

## Try the interface

From the repository root, run `python -m http.server 8000 --bind 127.0.0.1 --directory mainproject` and open [localhost:8000](http://localhost:8000/). You can also open [index.html](mainproject/index.html) directly. Font Awesome icons require an internet connection.

1. Open the cart preview, then select search. The cart closes when the search field opens.
2. Narrow the window to phone width and open the navigation menu.
3. Switch between the menu, search and cart. Only one panel should stay open at a time.

## Implementation

| File | Responsibility |
| --- | --- |
| [index.html](mainproject/index.html) | Storefront markup and product cards |
| [style.css](mainproject/css/style.css) | Layout, typography and component styles |
| [media.css](mainproject/css/media.css) | Breakpoints from 991px down to 360px |
| [script.js](mainproject/js/script.js) | Toggles the active panel and closes the other two |

This is a front-end prototype. Cart contents are illustrative and checkout is outside the scope of the demo.
