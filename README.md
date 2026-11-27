# Portfolio

![Banner: an open portfolio case holding three sheets with simple shapes, next to a storage box tied with string and a fallen leaf](docs/banner.png)

My 2025 portfolio site: one static page built with HTML, CSS and a little JavaScript. This repository is archived and kept for reference.

Current portfolio: https://suphanut.pages.dev

## What it does

- Shows a home section with a photo, a name and a short introduction.
- Rotates the job titles under the name every 2 seconds.
- Lists training experience as cards, some with links to certificates.
- Lists projects as cards with links.
- Shows contact links in a contact section and an email address in the footer.
- Links to social profiles from the nav bar.
- Opens and closes the nav menu with a hamburger button on small screens.

## Why

It was my personal portfolio page in 2025. It shows my experience, projects and contact links as they were then. It has been replaced by https://suphanut.pages.dev.

## Tech stack

- HTML, CSS and plain JavaScript (`controller.js`)
- Bulma 0.3.1 and Font Awesome 4.6.3, loaded from public CDNs

## How to run

The site has no build step, no dependencies to install and no environment variables.

1. Open `index.html` in a browser.

   ```bash
   open index.html
   ```

2. Or serve the folder with any static file server, for example:

   ```bash
   python3 -m http.server 8000
   ```

   Then open http://localhost:8000.

## Example

1. Open the page. The title under the name changes every 2 seconds.
2. Select Projects in the nav bar. The page scrolls to the project cards.
3. Make the window narrower than a tablet. Select the hamburger button to open the menu, then select a menu item to close it.

## Limits

- All content is hard-coded in `index.html`. There is no data file or CMS.
- The page needs internet access, because Bulma and Font Awesome load from CDNs.
- Bulma 0.3.1 and Font Awesome 4.6.3 are old versions.
- Images have generic alt text ("Image") or none.
- The nav label and section ID "Contack" are misspelled.
- The repo has no tests and no deployment config.

## Licence

This repository has no licence file, so default copyright applies. The Node.js, Vue, PHP, Facebook and LINE logos in `assets/img/` belong to their owners, and the repo has no credits or licence information for them.
