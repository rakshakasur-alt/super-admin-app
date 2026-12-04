# Hotel directory and onboarding

## What this feature does

The hotel directory is the central place to browse and operate on hotel tenants. Administrators can filter by status, sort by date/name/engagement, open a guest-menu preview, create or edit a tenant, approve or suspend a hotel, and permanently delete a hotel after confirmation.

Hotel creation also establishes a menu ID and can generate an owner setup link and send an invitation email.

## Where the code lives

- Hotel list, filters, sorting, live updates, and actions: [src/pages/HotelsList.jsx](../../src/pages/HotelsList.jsx)
- Create tenant and prepare owner invite: [src/components/CreateHotelModal.jsx](../../src/components/CreateHotelModal.jsx)
- Edit tenant settings/contact/location: [src/components/EditHotelModal.jsx](../../src/components/EditHotelModal.jsx)
- Hotel data access and writes: [src/lib/supabaseClient.js](../../src/lib/supabaseClient.js)
- Destructive-action confirmation: [src/components/ConfirmModal.jsx](../../src/components/ConfirmModal.jsx)

## Libraries

- **React** controls filters, edit/create dialogs, and action status.
- **React Router** reads `?status=` filters and links to hotel details.
- **Supabase JavaScript client** reads and changes hotel data and listens for database changes.
- Browser **Clipboard API** supports copying menu IDs and invitation links.

## Business flow

### Directory

- The list filters the hotel records by `pending`, `verified`, or `suspended`; the filter can also be preselected with `/hotels?status=pending`.
- Sorting happens in the browser by registration date, visits, AR views, or name.
- `fetchAllHotels` adds dish counts, event counts, owner records, and a normalized plan to hotel rows.
- A Supabase Realtime subscription reloads the list when the `hotels` table changes.
- Approvals and suspensions update the status; deletion asks for confirmation because it is permanent.

### Creating a hotel

- The form requires a non-empty hotel name and a subdomain of at least three characters. It suggests a subdomain from the name but allows edits.
- The database helper creates a new menu ID and inserts the hotel as `verified`, with initial theme/header configuration.
- If an owner email is provided, the helper generates an owner setup URL and attempts to send an OTP invitation email. The result tells the admin whether email dispatch succeeded.

### Editing a hotel

The edit form updates tenant name, subdomain, status, owner email, currency, contact details, operating hours, address, coordinates, and theme configuration. Optional columns can be absent on older database schemas; the data helper retries after removing the specific missing optional column.

## Code excerpt

New hotels are created with a unique menu identifier and an initial status:

```js
const menuId = typeof crypto !== 'undefined' && crypto.randomUUID
  ? crypto.randomUUID()
  : `menu-${Date.now()}`;

let { data: newHotel, error: insertError } = await supabase
  .from('hotels')
  .insert({
    name: trimmedName,
    subdomain: cleanSubdomain,
    menu_id: menuId,
    status: 'verified',
    owner_email: trimmedEmail || null,
    theme_config: {
      blockOrder: ['image', 'info', 'showcase'],
      headerData: {
        title: trimmedName,
        subtitle: 'Fresh, premium dishes with AR previews.',
        categories: ['All', 'Starters', 'Main', 'Desserts', 'Veg'],
        background: 'linear-gradient(135deg, #0f172a 0%, #1d4ed8 100%)'
      }
    }
  })
```

The full insert, compatibility fallback, and invitation flow are in [`createHotelAdmin`](../../src/lib/supabaseClient.js). The UI is shared by the dashboard and directory through [src/components/CreateHotelModal.jsx](../../src/components/CreateHotelModal.jsx).

## Related tests

See [tests/HotelsDirectory.test.jsx](../../tests/HotelsDirectory.test.jsx) for directory behavior and [tests/EdgeCases_SuperAdmin.test.jsx](../../tests/EdgeCases_SuperAdmin.test.jsx) for additional admin edge cases.
