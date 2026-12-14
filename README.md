# Evolve The Cosmos
Official website for evolvethecosmos.com
Built with: HTML, CSS, Tailwind
Hosted on: Netlify
Brand: Retro-futurism | Deep space blacks | Electric cyan

## Editing the landing page
Styles are prebuilt with Tailwind (no build step on Netlify). After changing Tailwind classes in `index.html` or `main.js`, run:

    npx tailwindcss@3 -i src/input.css -o styles.css --minify

and commit the new `styles.css`. Security headers and the landing page's Content-Security-Policy are in `_headers`; add any new outside script's domain there.
