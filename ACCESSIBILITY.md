# Accessibility

I aim to make [peter-eshak.web.app](https://peter-eshak.web.app) usable and comfortable for as many visitors as possible, in both English (LTR) and Arabic (RTL).

## What's in place

- **Bilingual & RTL support**: Dedicated `/en` and `/ar` routes with logical CSS properties so layouts mirror correctly for right-to-left reading.
- **Reduced motion**: Motion-heavy elements (such as the tech orbit and transitions) respect the user's `prefers-reduced-motion` preference.
- **Keyboard navigation**: Core navigation and the `⌘/Ctrl + K` command palette support keyboard interaction.
- **Themes**: Both light and dark themes are available with design tokens defined in `src/app/globals.css`.
- **Linting**: ESLint runs `eslint-plugin-jsx-a11y` (via `eslint-config-next`) in CI on every pull request.

## Known limitations

- The Open Graph preview image (`opengraph-image.tsx`) currently renders Latin text only because the bundled OG renderer font lacks Arabic glyphs.
- If you encounter any barrier with screen readers, keyboard focus, color contrast, or zooming, I want to know so I can fix it.

## Reporting an accessibility barrier

Please open a [GitHub issue](https://github.com/Peter-Eshak-Abdo/peter-eshak/issues/new/choose) or email **petereshak11@gmail.com** with:

- The page URL and language (`/en` or `/ar`)
- A brief description of the issue
- Your browser, device, or assistive technology (if relevant)
