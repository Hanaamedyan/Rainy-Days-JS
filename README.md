# Rainy Days - JavaScript 1

![Rainy Days online store](images/readme-screenshot-js.jpg)

An interactive online store for Rainy Days, a fictional rain jacket brand, built for the JavaScript 1 course at Noroff. Products are fectched from the Noroff Rainy Days API, and users can browse, filter and buy jackets through a working cart.

## Description

This project builds on my earlier HTML & CSS Rainy Days design and adds dynamic content and a full shopping flow with vanilla JavaScript.

- Product listing fetched form the Rainy Days API
- Product detail page loaded by product id, with size selection
- Quick add to cart from the product list
- Cart stored in `localStorage`, with quantity buttons, sizes and correct totals
- Checkout and simulated order confirmation
- Loading spinners and clear error messages
- Accessible markup: skip link, visible focus states, `aria-live` and semantic headings

### Improvements (Portfolio 1)

- **Quick add with size choice:** users can now choose a size on the product card instead of quick add defaulting to M
- **Bug fix:** the size error message no longer stays visible after a size is chosen
- **Code quality:** removed 26 unused images, added `.gitignore`, reused `formatPrice` from `ui.js`

## Built with

- HTML5
- CSS
- Vanilla JavaScript
- [Noroff Rainy Days API](https://docs.noroff.dev/docs/v2/e-commerce/rainy-days)
- [Font Awesome for icons](https://fontawesome.com/)

## Getting started

### Installing

1. Clone the repo:

```bash
git clone https://github.com/Hanaamedyan/Rainy-Days-JS.git
```

2. No dependencies need to be installed.

### Running

The project uses ES modules, so it does need to run on a local server. Open the folder in VS Code and start it with the Liver Server extension.

**Live site:** https://hanaamedyan.github.io/Rainy-Days-JS/

## Contributing

This is a school project and is not open for any contributions, but feedback is welcome. Open an issue if you spot a bug.

## Contact

[My GitHub profile](https://github.com/Hanaamedyan)

[My LinkedIn page](https://www.linkedin.com/in/hana-amedyan-6b9b10234/)

## Acknowledgements

- Noroff course material: JavaScript 1 (FM1AIJ110) and HTML & CSS (FM1AIHC10)
- Teacher feedback from the JS1 assessment, used for Portfolio 1 improvements
- [Noroff API documentation](https://docs.noroff.dev/)
- AI use is documented in [`AI_LOG.md`](AI_LOG.md)
