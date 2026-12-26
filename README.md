# Manuel Doncel Martos Portfolio

My portfolio using [Astro][astro] and [TailwindCSS](https://tailwindcss.com/).
No JavaScript in final build.

> [!NOTE]
> Based on [astro-developer-portfolio](https://github.com/devidevio/astro-developer-portfolio-template).

## Deployed

Check out: [manuelarte.github.io][manuelarte.github.io].

## Tech Stack

- [Astro][astro]
- [TailwindCSS](https://tailwindcss.com/)
- [Shiki](https://github.com/shikijs/shiki)

## Getting Started

```sh
# 1. Install dependencies
pnpm install

# 2. Run the development server
pnpm dev

# 3. Build for production
pnpm build

# Deploy the contents of the `./dist` folder wherever you like.
```

## Customization

### Site & Domain Configuration

- Modify `astro.config.mjs` to update the deployed `site` URL and build integrations.
- Update metadata, OpenGraph, and Twitter values in `src/layouts/Layout.astro`.
- Update the domain and robots configuration in `public/robots.txt` if the site is deployed elsewhere.

### Theme Customization

- Adjust the primary theme color in `src/styles/global.css` (`@theme`), to fit your branding.

### Updating Content & SEO

Edit the content in these files:

- `src/pages/index.astro` – About, experience, speaking engagements, and work section content.
- `src/components/Socials.astro` – Social media links.
- `src/components/Profile.astro` – Personal profile image component.
- `src/components/ContentProjects.astro` – Selected project names, descriptions, repositories, and technology tags.
- `src/components/ContentLinters.astro` – Developer tools and linters.

### Logo & OpenGraph Image

- Update these files:
  - `/public/img/logo.svg` (your logo)
  - `/public/img/meta.png` (your OpenGraph image)

Need a free OpenGraph image? Check the [og-image-generator website](https://tailwind-generator.com/og-image-generator/generator).

### Sitemap & Robots.txt

- Adjust `/public/robots.txt` to match your domain.

[astro]: https://astro.build/
[manuelarte.github.io]: https://manuelarte.github.io
