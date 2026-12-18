# Alejandro Padilla — Portfolio

Bilingual portfolio built with Astro and Tailwind CSS. English: `/`; Spanish: `/es/`.

## Local development

```sh
pnpm install --frozen-lockfile
pnpm dev
```

## Validation and preview

```sh
pnpm build
pnpm preview
```

The build validates Astro/TypeScript and creates `dist/`.

## GitHub Pages

The legacy website is preserved as branch `version-1.0` and tag `v1.0.0`.
The Astro source belongs on `main`. GitHub Pages must use **GitHub Actions** to build Astro; serving the source branch directly will not render the site.
Deployment remains a separate, manual step until authorized.
