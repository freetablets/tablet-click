# Connected Tablet Help

A production-ready static website for Vercel about low-income tablet assistance, Lifeline eligibility, provider comparison, safe application steps, and current 2026 device-support options in the United States.

## Deployed URL placeholder

Canonical URL used across the site:

`https://connected-tablet-help.vercel.app/`

Update this value in HTML files, `sitemap.xml`, and `robots.txt` if you deploy to a different Vercel project URL or custom domain.

## Folder structure

```text
connected-tablet-help/
├── index.html
├── how-tablet-assistance-works/
│   └── index.html
├── provider-comparison-guide/
│   └── index.html
├── eligibility-and-documents/
│   └── index.html
├── about-this-resource/
│   └── index.html
├── assets/
│   ├── css/styles.css
│   ├── js/main.js
│   └── img/*.webp
├── 404.html
├── robots.txt
├── sitemap.xml
├── vercel.json
└── package.json
```

## Vercel deployment steps

1. Upload this folder to a GitHub repository.
2. Open Vercel and import the repository.
3. Framework preset: Other.
4. Build command: `npm run build` or leave empty.
5. Output directory: leave empty or use `.`.
6. Deploy.

## SEO notes

- Each page includes a unique title and meta description.
- Each page includes canonical and Open Graph tags using `https://connected-tablet-help.vercel.app/`.
- Homepage includes WebSite, Organization, WebPage, and FAQPage JSON-LD.
- Content pages include Article, WebPage, BreadcrumbList, and FAQPage where FAQs exist.
- About page uses AboutPage and BreadcrumbList schema.
- `robots.txt` points to the sitemap.
- The project includes local `.webp` images and no external image dependencies.

## Backlink placement

Only two contextual links point to `freetablet.click`:

1. Homepage: `https://freetablet.click/`
2. Provider comparison page: `https://freetablet.click/airtalk-wireless/`

No sitewide footer, navigation, sidebar, or repeated owned-domain links were added.

## Compliance position

The site clearly states that Connected Tablet Help is independent, educational, not affiliated with the FCC, USAC, Lifeline, or any wireless provider, and does not process applications, distribute tablets, or guarantee approval.
