# Tech Convergence 2027

A responsive vanilla Vite landing page for the Tech Convergence 2027 conference.

## Development

```sh
npm install
npm run dev
```

## Build

```sh
npm run build
npm run preview
```

## Deploy to GitHub Pages

In the repository's **Settings → Pages**, set the build and deployment source to **GitHub Actions**. Merging or pushing to `main` builds the site and deploys the `dist/` output. The deployment can also be started manually from the **Actions** tab.

The site uses relative asset paths, so the repository Pages URL works before a custom domain is configured. Add a custom domain under **Settings → Pages** once it has been purchased and its DNS records are configured.

The canonical URL, event structured data, `public/robots.txt`, and `public/sitemap.xml` support search indexing. Keep the event dates and sitemap domain in sync with the published site if either changes.

Speaker names and the no-profile placeholder are maintained in `index.html`. Replace placeholder profile images in `public/` and update presentation details as they are confirmed. Registration and partnership destinations are clearly located in `index.html`.
