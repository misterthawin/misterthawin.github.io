# Thawin Yindee — Portfolio

A lightweight, responsive portfolio for introducing me and sharing selected projects. The site is built as a single static HTML page with CSS included; it has no build step, JavaScript dependency, or third-party assets.

## Preview locally

From the repository root, run:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Publish

The `CNAME` file sets the intended custom domain to `misterthawin.me`. To publish with GitHub Pages, configure the repository to deploy the `main` branch from the root directory and ensure the domain's DNS records point to GitHub Pages.

## Update the site

Edit `index.html` and commit the change to `main`. Project links and the introduction are kept directly in the page so they are easy to maintain.
