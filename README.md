# Osborne Fernandes — Professional Portfolio

A responsive, static HTML portfolio presenting Osborne Fernandes's experience across IT operations, hardware engineering, networking, software development and applied AI.

## Live website

https://ozzy.osbornefernds.workers.dev/

## Repository structure

- `index.html` — page structure, styling and client-side interactions.
- `Image/` — profile and branding images.
- `Project/` — portfolio project screenshots.
- `robots.txt` — crawler directives and sitemap location.
- `sitemap.xml` — sitemap for the public website.
- `llms.txt` — concise, machine-readable portfolio overview.

## Run locally

This is a static website. No Node.js build step or package installation is required.

1. Clone or download this repository.
2. Open `index.html` in a browser, or serve the folder with any static HTTP server.
3. Deploy the repository contents to a static hosting service.

## Deployment

The site is currently configured with the public URL and metadata for the Cloudflare Workers subdomain shown above. If the production domain changes, update the canonical URL, Open Graph URL, structured data, sitemap and robots sitemap reference together.

## Maintenance checklist

- Verify every project URL before describing it as a live demonstration.
- Keep project status and personal contribution descriptions accurate.
- Optimise profile and project images; the current PNG assets are relatively large and should be converted to appropriately sized WebP/AVIF files before replacing them.
- Test navigation, project filters, keyboard access, mobile layouts, image loading and Core Web Vitals after content changes.
- Label client work, demonstrations, concepts and prototypes accurately; do not imply that a visible interface is production-ready.
- Update the sitemap `lastmod` value only when the public page is materially changed.

## Notes

The project is intentionally kept as a lightweight static site. A framework or build pipeline is not required for its current scope. Image optimisation and a real-device performance audit remain worthwhile before treating the site as finished.
