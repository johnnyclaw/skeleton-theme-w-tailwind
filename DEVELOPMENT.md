# Skeleton Theme + Tailwind + View Transitions

A clean Shopify skeleton theme with Tailwind CSS and native CSS View Transitions pre-configured.

## Quick Start

1. Clone this repo as your new project
2. Download Tailwind standalone CLI:
   ```bash
   curl -sLO https://github.com/tailwindlabs/tailwindcss/releases/latest/download/tailwindcss-macos-arm64
   chmod +x tailwindcss-macos-arm64
   mv tailwindcss-macos-arm64 tailwindcss
   ```
3. Run `bin/watch-css` in one terminal
4. Run `shopify theme dev` in another

## Tailwind

- Config: `tailwind.config.js`
- Input: `src/tailwind.css`
- Output: `assets/tailwind.css` (committed)
- Build: `bin/build-css`
- Watch: `bin/watch-css`

Extend `tailwind.config.js` with your project's custom colors, fonts, etc.

## View Transitions

Native CSS View Transitions are enabled in `assets/view-transitions.css`. No JavaScript required. Won't conflict with Shopify's JS.

### How to use

**Automatic:** Every page navigation gets a subtle cross-fade by default.

**Morph elements between pages:** Give the same `view-transition-name` to an element on both pages:

```html
<!-- On collection page -->
<img src="..." style="view-transition-name: product-{{ product.handle }};">

<!-- On product page -->
<img src="..." style="view-transition-name: product-{{ product.handle }};">
```

The browser will automatically morph them together during navigation.

**Built-in classes:**
- `.vt-product-image` — morph product images (scale effect)
- `.vt-product-title` — morph product titles
- `.vt-slide` — slide up/down effect (use with unique `view-transition-name`)

**Custom transitions:**
1. Add `view-transition-name: my-thing;` (inline style or CSS class)
2. Define animations:
   ```css
   ::view-transition-old(my-thing) { animation: ...; }
   ::view-transition-new(my-thing) { animation: ...; }
   ```

### Browser support
Chrome/Edge 126+, Safari 18+. Falls back gracefully to instant navigation in older browsers.
