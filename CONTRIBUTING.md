# Contributing

Thanks for taking an interest in this repository! This is the source code for the personal portfolio of Peter Eshak Abdo ([peter-eshak.web.app](https://peter-eshak.web.app)).

Because it is a personal site, bug reports, typo fixes, accessibility improvements, and performance suggestions are especially welcome. Please open an issue before making large design or content changes.

## Prerequisites

- Node.js `>= 20.9.0` (CI uses Node 22)
- npm

## Local setup

```bash
git clone https://github.com/Peter-Eshak-Abdo/peter-eshak.git
cd peter-eshak
npm ci
npm run dev
```

## Making changes

- Keep both locales in sync (`en` and `ar`, with RTL support via logical CSS properties).
  - UI strings live in `src/i18n/en.ts` and `src/i18n/ar.ts`.
  - Portfolio content lives in `src/content/*.ts` and is validated with zod at build time.
- If you add or replace source assets under `assets/`, regenerate optimized media with `npm run images` and commit the updated files in `public/media/`.
- Run the full check suite before opening a pull request:

```bash
npm run check   # lint + typecheck + production build
```

## Pull requests

1. Create a descriptive branch from `main`.
2. Keep changes focused and small.
3. Verify both `/en` and `/ar` routes (desktop and mobile, light and dark themes) when making UI changes.
4. Make sure `npm run check` passes cleanly.
5. Open a PR using the repository's pull request template.

## Security issues

Please do not open public issues for security vulnerabilities. Follow [SECURITY.md](SECURITY.md) instead.

## Code of conduct

By participating in this repository, you agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md).
