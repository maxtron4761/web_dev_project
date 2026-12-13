# Sketch Cafe — web dev project

A static website for a campus cafe, "Sketch Cafe by Apollo Sindoori". It uses only
HTML and CSS, plus a few small inline scripts. There is no backend and no build
step.

## Pages

| File | Page |
| --- | --- |
| `index.html` | Home, hero, features, footer |
| `menu.html` | Menu with category tabs |
| `cart.html` | Cart |
| `checkout.html` | Checkout |
| `order-confirmed.html` | Order confirmation |
| `login.html` | Login |
| `contact.html` | Contact |

Each page has its own stylesheet: `style.css`, `menu.css`, `cart.css`,
`checkout.css`, `login.css` and `contact.css`. `order-confirmed.html` reuses
`checkout.css`.

## Run

Open `index.html` in a browser. Or serve the folder:

```bash
python -m http.server 8080
```

Then open http://localhost:8080.

## What works

- `menu.html` has an inline script that filters the menu cards by category.
- A few pages have small inline scripts for form and cart display.
- Fonts and images load from Google Fonts and Google-hosted image links, so the
  pages need internet access.

## What is a mockup

- The cart count is a fixed number in the HTML. No cart state is saved.
- Many links point to `#` or to the page itself.
- Forms do not send data anywhere. There is no server.
- Menu prices and items are typed into the HTML.

This repo is the early visual version of the same cafe site that later grew into
the [SKETCH](https://github.com/maxtron4761/SKETCH) repo.
