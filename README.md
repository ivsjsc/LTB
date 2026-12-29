# LTB · Product catalog and dealer portal

Visitors can browse products and contact the business. Dealers have a separate area for signing in and creating requests.

| Journey | Source |
| --- | --- |
| Browse products | [Catalog](src/pages/san-pham.astro) · [Product card](src/components/ProductCard.astro) |
| Enquire about distribution | [Partner page](src/pages/doi-tac-phan-phoi.astro) · [Lead form](src/components/LeadForm.astro) |
| Create a dealer request | [Dealer area](src/pages/dai-ly/index.astro) · [Request page](src/pages/dai-ly/tao-yeu-cau.astro) |

## Run locally

With Node.js and npm installed, run `npm ci` and `npm run dev`. Use `npm run build` followed by `npm run preview` to inspect the Astro build.

Check the catalog and dealer navigation at phone and desktop widths. Use test data and an isolated backend before submitting forms.
