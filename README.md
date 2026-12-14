<div align="center">
  <img src=".github/assets/banner.png" alt="Sketch Cafe banner" width="100%" />
</div>

<h1 align="center">Sketch Cafe</h1>

<p align="center"><b>The first visual version of the campus cafe site.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML-5-E34F26?logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS-3-1572B6?logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/Backend-none-6B7280" alt="No backend" />
  <img src="https://img.shields.io/badge/Build-none-6B7280" alt="No build step" />
</p>

<p align="center">
  <a href="#pages">Pages</a> ·
  <a href="#run">Run</a> ·
  <a href="#what-works">What works</a> ·
  <a href="#what-is-a-mockup">Mockup limits</a>
</p>

---

A static website for a campus cafe, **Sketch Cafe by Apollo Sindoori**. HTML and CSS, plus a few small inline scripts. No backend and no build step.

This repo is the early visual version of the site that later grew into the [SKETCH](https://github.com/maxtron4761/SKETCH) repo.

## At a glance

| | |
|---|---|
| **Type** | Static multi-page site |
| **Pages** | 7 |
| **Styles** | One stylesheet per page |
| **Runtime** | Any browser |

## Pages

| File | Page |
|---|---|
| `index.html` | Home: hero, features, footer |
| `menu.html` | Menu with category tabs |
| `cart.html` | Cart |
| `checkout.html` | Checkout |
| `order-confirmed.html` | Order confirmation |
| `login.html` | Login |
| `contact.html` | Contact |

Each page has its own stylesheet: `style.css`, `menu.css`, `cart.css`, `checkout.css`, `login.css`, `contact.css`. `order-confirmed.html` reuses `checkout.css`.

## Run

Open `index.html` in a browser. Or serve the folder:

```bash
python -m http.server 8080
```

Then open http://localhost:8080.

## What works

- `menu.html` has an inline script that filters menu cards by category.
- A few pages have small inline scripts for form and cart display.
- Fonts and images come from Google Fonts and Google-hosted links, so pages need internet access.

## What is a mockup

- The cart count is a fixed number in the HTML. No cart state is saved.
- Many links point to `#` or to the page itself.
- Forms send data nowhere. There is no server.
- Menu prices and items are typed into the HTML.

## Project structure

```text
index.html · menu.html · cart.html · checkout.html
order-confirmed.html · login.html · contact.html
style.css · menu.css · cart.css · checkout.css · login.css · contact.css
.github/assets/banner.png
```
