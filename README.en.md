[Português](README.md) · **English**

# Barbearia Alura

A three-page website for a fictional barbershop, built with plain HTML and CSS. It was one of my study projects on front-end fundamentals, using the fictional brand from **Alura**, a Brazilian tech school. The site is in Portuguese.

## Pages

| File | Content |
| --- | --- |
| `index.html` | Introduction, map, benefits and video |
| `produtos.html` | Services and prices: haircut, beard and full package |
| `contato.html` | Contact form and opening hours |

The form uses the browser's built-in validation, but it does not send the data anywhere.

## Tech stack

HTML5 · CSS3 · Google Fonts · embedded Google Maps and YouTube

## Getting started

```bash
git clone https://github.com/eubastosdev/barbearia-alura.git
cd barbearia-alura
python -m http.server 8000
```

Go to `http://localhost:8000`. Opening `index.html` directly also works, but the footer background only shows with a local server, because the CSS uses the absolute path `/img/bg.jpg`.

## Project structure

```text
index.html, produtos.html, contato.html
css/
├── reset.css         Removes the browser's default styles
├── style.css         Site styles
└── style-home.css    Home page styles (not in use)
img/                  Photos, icons and logos
```

## What I practiced

- Semantic structure: header, navigation, sections and footer
- Forms with `label`, input types and required fields
- Positioning, transitions and pseudo-classes in CSS
- A first adaptation to phones with a media query

## Next steps

- [ ] Replace `/img/bg.jpg` with a relative path so the background also works on GitHub Pages
- [ ] Finish adapting the home and services pages to phones
- [ ] Add alternative text to the images and the `lang` attribute to the services and contact pages
- [ ] Fix the markup of the opening hours table

## Author

**Luiz** · [GitHub](https://github.com/eubastosdev) · [LinkedIn](https://www.linkedin.com/in/luiz-pereira-3803a4335)
