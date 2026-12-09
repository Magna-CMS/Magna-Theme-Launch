# Launch

A clean, editorial starter theme for [Magna CMS](https://github.com/Magna-CMS/Magna) and Magna Pages.

![Launch home page](art/01-home.png)

## What it is

- Light and dark palettes. Every colour token carries a dark value, and the site follows the visitor's system setting or the scheme you choose.
- System fonts and no JavaScript.
- Theme views for the core blocks: hero (centred or split), features, FAQ, call to action, text, image and button.
- A plain header built from your primary menu, and a simple footer. Publish a `header` or `footer` template part in Magna Pages to replace either.

## Design tokens

Change these in the page builder's **Design** panel without touching code:

| Token | Default (light / dark) |
|---|---|
| Primary | `#2563eb` / `#60a5fa` |
| Text on primary | `#ffffff` / `#0b1220` |
| Text | `#0f172a` / `#e2e8f0` |
| Muted text | `#64748b` / `#94a3b8` |
| Surface | `#ffffff` / `#0b1220` |
| Alternate surface | `#f1f5f9` / `#131c2e` |
| Content width | `1152px` |
| Corner roundness | `0.5rem` |
| Base font size | `16px` |

## Demo content

The theme ships a small starter site for a fictional bookkeeping practice: Home, About and Contact pages plus a primary menu. Import it with **Import demo content** on the theme's card under **Themes → Installed**. The import only adds what your site does not already have; it never changes existing pages.

| | |
|---|---|
| ![Dark scheme](art/02-home-dark.png) | ![Mobile](art/04-mobile.png) |

## How to install

1. In your Magna admin panel, open **System > Themes** and switch to the Browse marketplace tab. Your site needs a connected Magna Account (**System > Magna Account**) because free themes are added to it.
2. Find Launch. Tick **Include demo content** if you want the Harbor & Pine starter pages, then choose **Get & install**.
3. Launch now appears on the Installed tab. Choose **Activate** to make it your site's theme. If you skipped the demo, **Import demo content** on the same card adds the Home, About and Contact pages and the primary menu later; it never changes pages you already have.
4. Adjust colours, content width, corner roundness and font size in the page builder's Design panel, and edit the demo pages in Magna Pages.

Magna Pages 0.9 or later must be installed first (**System > Plugins > Add New Plugin**). Documentation: this README.

## Requirements

- Magna CMS 1.7 or later
- [Magna Pages](https://github.com/Magna-CMS/Magna-Pages) 0.9 or later (the theme renders pages built with it)

## License

MIT. See [LICENSE](LICENSE).
