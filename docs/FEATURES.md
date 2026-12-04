# Super Admin feature reference

Use this index to find a capability, its route, and the code that implements it. The guides are grouped by business feature, not one guide per screen.

## Feature map

| Feature | Where to use it | Main implementation | Guide |
|---|---|---|---|
| Super-admin sign-in and password recovery | `/login`, `/reset-password` | `src/pages/Login.jsx`, `src/pages/ResetPassword.jsx`, `src/lib/supabaseClient.js` | [Admin access and password recovery](features/admin-access.md) |
| Platform health and approval overview | `/` | `src/pages/Overview.jsx`, `src/lib/supabaseClient.js` | [Platform overview](features/platform-overview.md) |
| Hotel directory, onboarding, and editing | `/hotels` | `src/pages/HotelsList.jsx`, `src/components/CreateHotelModal.jsx`, `src/components/EditHotelModal.jsx` | [Hotel directory and onboarding](features/hotel-directory-onboarding.md) |
| Hotel profile, subscription, and menu governance | `/hotels/:hotelId` | `src/pages/HotelDetail.jsx`, `src/lib/supabaseClient.js` | [Hotel detail and governance](features/hotel-detail-governance.md) |
| Guest content-report review and enforcement | `/reports` | `src/pages/ReportsQueue.jsx`, `src/lib/supabaseClient.js` | [Content reports and moderation](features/content-reports-moderation.md) |
| Owner announcements and global QR Merch link | `/notifications` | `src/pages/NotificationComposer.jsx`, `src/lib/supabaseClient.js` | [Announcements and QR Merch](features/announcements-and-qr-merch.md) |
| Theme, safety, and reusable interface controls | Across the console | `src/components/`, `src/lib/`, `src/tokens.css` | [Appearance and shared UI](features/appearance-and-shared-ui.md) |

## Application and libraries

- **React 18** builds the interface. Page-level state and effects use React hooks; there is no separate state-management library.
- **React Router** maps URLs to screens and protects the internal console routes.
- **Supabase JavaScript client** (`@supabase/supabase-js`) handles Auth and reads/writes to the Supabase database. The shared calls are in `src/lib/supabaseClient.js`.
- **lucide-react** supplies the sun/moon icons in the theme switch.
- **Vite** runs and builds the app; **Jest** and React Testing Library are used for tests.

## Where to start reading the code

- Route definitions and authorization gate: [src/App.jsx](../src/App.jsx)
- Supabase client and feature data operations: [src/lib/supabaseClient.js](../src/lib/supabaseClient.js)
- CSS variables for dark/light appearances: [src/tokens.css](../src/tokens.css)
- Existing feature tests: [tests/](../tests)

For each feature, its guide explains the user/business flow in plain English, lists the libraries and key files, and includes a small code excerpt to help locate the underlying logic.
