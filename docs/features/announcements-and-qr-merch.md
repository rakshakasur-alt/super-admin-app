# Announcements and QR Merch

## What this feature does

The Notifications area contains two platform-wide tools:

1. Compose announcements for all hotel owners, a hotel status group, or one selected hotel; review sent announcements and remove them.
2. Set the global QR Merch/physical-standee store URL used by hotel owners' standee customizers.

## Where the code lives

- Composer, targeting controls, sent-history UI, global URL form: [src/pages/NotificationComposer.jsx](../../src/pages/NotificationComposer.jsx)
- Notification and platform-setting database operations: [src/lib/supabaseClient.js](../../src/lib/supabaseClient.js)
- Confirmation UI for notification deletion: [src/components/ConfirmModal.jsx](../../src/components/ConfirmModal.jsx)

## Libraries

- **React** manages message form, delivery state, history, and QR Merch setting state.
- **Supabase JavaScript client** writes and reads platform notifications/settings.
- **Supabase Auth** supplies the current administrator ID stored as the notification creator.

## Business flow

### Announcements

- A title and message are required. The category is `info`, `update`, `warning`, or `critical`.
- Recipients can be all hotel owners, hotels with a selected status, or a specific hotel.
- The form converts the selected target into `target_type` and `target_value`, then stores it in `platform_notifications`.
- The helper normalizes older/alternate category names (for example `alert` becomes `critical`) and tags messages as created by a super admin.
- Sent notifications are shown newest first. Read counts are enriched from `notification_reads`.

### QR Merch setting

- The setting is stored as the `qr_merch_url` key in `platform_settings`; the helper first tries platform-setting RPCs and falls back to table read/upsert.
- Leaving the URL blank intentionally allows the hotel-side customizer to show its “Coming Soon” state.

## Code excerpt

The composer maps a status-targeted notice to a specific hotel status; a single-hotel target must resolve to a hotel ID:

```js
let effValue = null;
if (targetType === 'status') {
  effValue = targetValue || 'verified';
} else if (targetType === 'hotel') {
  effValue = targetValue || hotels[0]?.id || null;
  if (!effValue) {
    setError('Please select a target hotel.');
    return;
  }
}
```

See the form handler in [src/pages/NotificationComposer.jsx](../../src/pages/NotificationComposer.jsx), the sender in [`sendPlatformNotification`](../../src/lib/supabaseClient.js), and QR Merch persistence in [`getQrMerchUrl`](../../src/lib/supabaseClient.js) / [`setQrMerchUrl`](../../src/lib/supabaseClient.js).

## Related tests

See [tests/ModerationAndAnnouncements.test.jsx](../../tests/ModerationAndAnnouncements.test.jsx).
