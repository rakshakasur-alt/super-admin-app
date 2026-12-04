# Hotel detail and governance

## What this feature does

The hotel detail view is the support and governance workspace for one tenant. It brings together tenant identity, owner/contact information, location, uploaded brand assets, menu dishes, and subscription details. Administrators can change hotel status/plan, edit details, preview the guest menu, suspend/reactivate dishes, or permanently delete a dish or hotel.

## Where the code lives

- Hotel profile, asset inspection, menu dish controls: [src/pages/HotelDetail.jsx](../../src/pages/HotelDetail.jsx)
- Edit form for hotel settings: [src/components/EditHotelModal.jsx](../../src/components/EditHotelModal.jsx)
- Detail queries and governance operations: [src/lib/supabaseClient.js](../../src/lib/supabaseClient.js)
- Currency formatting: [src/lib/formatters.js](../../src/lib/formatters.js)
- Safe external links for owner-provided media: [src/lib/safeUrl.js](../../src/lib/safeUrl.js)

## Libraries

- **React** loads the detail record and keeps the UI synchronized after actions.
- **React Router** reads the hotel ID from `/hotels/:hotelId` and returns to the directory after deletion.
- **Supabase JavaScript client** loads hotel, owner, dish, and related data and persists governance changes.

## Business logic in plain English

- The page fetches one hotel, its active (not soft-deleted) dishes, hotel-owner records, and the owner's profile/email when available.
- The hotel plan is read from the plan column, then `theme_config.plan`, and defaults to `free`.
- A plan change tries the `set_hotel_plan` database RPC first, then updates the hotel record and stores the plan in `theme_config` for compatibility.
- Verifying a hotel uses the shared status update operation; suspending takes the public hotel menu offline according to the UI's warning.
- Dish suspension stores a reason and allows later reactivation. Permanent dish/hotel deletion is separately confirmed.
- Currency display uses the hotel's currency code. Asset “View Full” links only appear when the URL is an absolute `http:` or `https:` URL.
- For guest-menu preview, the canonical menu ID is preferred; a subdomain-based URL is used only when there is no menu ID.

## Code excerpt

The menu preview prefers the stable menu ID and opens the corresponding guest menu:

```jsx
{hotel.menu_id && (
  <a
    href={`${(import.meta.env.VITE_GUEST_APP_URL || 'https://localhost:4175').replace(/\/+$/, '')}/menu/${hotel.menu_id}`}
    target="_blank"
    rel="noreferrer"
  >
    Preview Guest Menu
  </a>
)}
```

The real URL uses `VITE_GUEST_APP_URL` (with a local fallback) in [src/pages/HotelDetail.jsx](../../src/pages/HotelDetail.jsx). Data loading and actions are handled by helpers such as [`fetchHotelDetail`](../../src/lib/supabaseClient.js) and [`setDishSuspensionAdmin`](../../src/lib/supabaseClient.js).

## Related tests

See [tests/HotelsDirectory.test.jsx](../../tests/HotelsDirectory.test.jsx) and [tests/EdgeCases_SuperAdmin.test.jsx](../../tests/EdgeCases_SuperAdmin.test.jsx).
