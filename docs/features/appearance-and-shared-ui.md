# Appearance and shared UI

## What this feature does

This guide covers shared interface behavior used across features: dark/light appearance, confirmation dialogs, password input assistance, currency formatting, safe external links, page titles, and the app-level runtime-error screen. These are shared building blocks rather than standalone business pages.

## Where the code lives

- Dark/light mode and token definitions: [src/components/ThemeToggle.jsx](../../src/components/ThemeToggle.jsx), [src/tokens.css](../../src/tokens.css), [public/theme-init.js](../../public/theme-init.js)
- Confirmation dialog: [src/components/ConfirmModal.jsx](../../src/components/ConfirmModal.jsx)
- Password input: [src/components/PasswordField.jsx](../../src/components/PasswordField.jsx)
- Toast notifications: [src/components/Toast.jsx](../../src/components/Toast.jsx)
- Runtime error fallback: [src/components/ErrorBoundary.jsx](../../src/components/ErrorBoundary.jsx)
- Currency and safe URL helpers: [src/lib/formatters.js](../../src/lib/formatters.js), [src/lib/safeUrl.js](../../src/lib/safeUrl.js)
- Page title hook: [src/lib/useDocumentTitle.js](../../src/lib/useDocumentTitle.js)

## Libraries

- **React** implements the reusable components and hooks.
- **lucide-react** provides the sun/moon icons.
- Browser APIs used include `localStorage`, `document.title`, `URL`, and timers. No separate styling framework is installed; the app uses CSS variables and inline styles.

## Behavior in plain English

- Theme starts from the saved `sa-theme` preference; when absent, it follows the operating system and defaults to dark. Selecting a theme writes it to `localStorage` and sets `data-theme` on the document root.
- `tokens.css` defines the color, spacing/radius, and shadow variables used by the interface; light mode overrides the dark-first values.
- `ConfirmModal` presents consistent confirmation UI and can close on Escape or a backdrop click.
- `PasswordField` supports reveal/hide, Caps Lock warning, and optional strength/requirements/match indicators. The actual password acceptance policy is in `src/lib/passwordPolicy.js` and is described in the [admin access guide](admin-access.md).
- `Toast` is a timed, dismissible status message; `ErrorBoundary` catches render errors and offers reload/navigation actions.
- `formatCurrency` uses `Intl.NumberFormat` with a fallback. `safeExternalUrl` permits only absolute HTTP(S) URLs for links to owner-provided media.
- `useDocumentTitle` sets a consistent page title and restores the previous title when the screen unmounts.

## Code excerpt

The selected theme is applied to the root element and remembered for the next visit:

```js
useEffect(() => {
  document.documentElement.setAttribute('data-theme', theme);
  localStorage.setItem('sa-theme', theme);
}, [theme]);
```

See [src/components/ThemeToggle.jsx](../../src/components/ThemeToggle.jsx) and the matching `[data-theme="light"]` values in [src/tokens.css](../../src/tokens.css).
