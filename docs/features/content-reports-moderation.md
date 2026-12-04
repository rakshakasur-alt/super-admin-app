# Content reports and moderation

## What this feature does

The reports queue lets platform administrators review guest-submitted flags about menu content, contact the affected hotel owner, change report status, and suspend/reactivate a reported dish. Reports can also be dismissed or permanently deleted.

## Where the code lives

- Report queue, filters, action UI: [src/pages/ReportsQueue.jsx](../../src/pages/ReportsQueue.jsx)
- Report/dish/notification database operations: [src/lib/supabaseClient.js](../../src/lib/supabaseClient.js)
- Confirmation dialog for destructive or dismiss actions: [src/components/ConfirmModal.jsx](../../src/components/ConfirmModal.jsx)

## Libraries

- **React** stores reports, filter selection, and per-action loading state.
- **React Router** links each report to the owning hotel's detail view.
- **Supabase JavaScript client** loads and updates `content_reports`, `dishes`, and `platform_notifications`.
- Supabase **Realtime** refreshes the queue when `content_reports` changes.

## Business flow

- The queue loads reports newest first, with hotel and dish details. If the database cannot return embedded relations, the data helper fetches the linked hotels/dishes separately.
- The in-memory filter groups reports into `open`, `reviewing`, `resolved`, and `dismissed`.
- An admin can mark a report as reviewing or resolved. Dismissal requires confirmation. Permanent report deletion is also confirmed.
- “Warn Owner” creates a critical platform notification addressed to that report's hotel and includes the report reason and dish name.
- Dish suspension toggles the dish state and records a reason tied to the guest report. The same action can reactivate it later.

## Code excerpt

The owner warning is sent only to the hotel connected to the report:

```js
const { error } = await sendPlatformNotification({
  title: `Action Required: Content Report Pending on "${dishName}"`,
  message: `A guest report regarding "${reasonLabel}" on "${dishName}" is pending. Please review and resolve this report in your Reports tab promptly, or administrative action (dish suspension) will be taken.`,
  type: 'critical',
  targetType: 'hotel',
  targetValue: report.hotel_id
});
```

The action is in [src/pages/ReportsQueue.jsx](../../src/pages/ReportsQueue.jsx); notification persistence is handled by [`sendPlatformNotification`](../../src/lib/supabaseClient.js).

## Related tests

See [tests/ModerationAndAnnouncements.test.jsx](../../tests/ModerationAndAnnouncements.test.jsx) for report moderation coverage.
