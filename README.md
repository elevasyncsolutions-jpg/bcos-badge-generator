# BCOS Badge Generator

Interactive web tool for generating BCOS trust badges to embed in your README.

## Features

- Enter a BCOS `cert_id` or GitHub repo URL
- Choose badge style: `flat`, `flat-square`, `for-the-badge`
- Live badge preview
- Copy Markdown or HTML embed code
- No backend — pure static HTML/JS
- Vintage terminal aesthetic matching [rustchain.org](https://rustchain.org)

## Usage

Open `index.html` in any browser, or visit the [live page](https://elevasyncsolutions-jpg.github.io/bcos-badge-generator).

1. Enter your BCOS certificate ID (e.g. `BCOS-A1B2C3D4`) or a GitHub repo URL
2. Select a badge style
3. Click **Generate**
4. Copy the Markdown or HTML embed code to your README

## API Reference

| Endpoint | Description |
|----------|-------------|
| `GET /bcos/badge/{cert_id}-{style}.svg` | Badge image |
| `https://rustchain.org/bcos/` | BCOS home |
| `https://rustchain.org/bcos/verify/{cert_id}` | Verification page |

Supported styles: `flat`, `flat-square`, `for-the-badge`

## License

MIT
