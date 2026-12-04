# Platform overview

## What this feature does

The overview gives administrators a quick snapshot of platform activity and the queues needing attention. It shows hotel totals by state, guest-menu visits, 3D AR views, pending hotel approvals, and open/reviewing guest reports. From there, an administrator can create a hotel, approve a pending hotel, open the relevant hotel/report workflow, or refresh the data.

## Where the code lives

- Dashboard calculations, cards, and approval action: [src/pages/Overview.jsx](../../src/pages/Overview.jsx)
- Hotel, report, and engagement queries: [src/lib/supabaseClient.js](../../src/lib/supabaseClient.js)
- Shared new-hotel form: [src/components/CreateHotelModal.jsx](../../src/components/CreateHotelModal.jsx)

## Libraries

- **React** hooks load and hold the dashboard data.
- **React Router** links the dashboard to hotel and report workflows.
- **Supabase JavaScript client** fetches hotel/report/event data and applies approvals.

## Business logic in plain English

- The page loads all hotels, all reports, and engagement totals at the same time.
- A hotel is counted as pending, active, or suspended based on its `status` field (`pending`, `verified`, or `suspended`).
- “Open Content Reports” includes reports with status `open` or `reviewing`.
- Visits and AR views count `menu_events` rows whose `event_type` is `site_visit` or `ar_view`.
- The dashboard shows up to five pending hotels and five active reports for quick triage; links lead to the full directories/queue.
- Approving a pending hotel changes its status to `verified` and reloads the dashboard data.

## Code excerpt

The main KPI data is fetched concurrently so one dashboard refresh loads all three data sources together:

```js
const [hotelsRes, reportsRes, engagementRes] = await Promise.all([
  fetchAllHotels('all'),
  fetchAllReports('all'),
  getHotelEngagementSummary()
]);
```

The counts derived from those results are in [src/pages/Overview.jsx](../../src/pages/Overview.jsx). Database reads and event counting are in [src/lib/supabaseClient.js](../../src/lib/supabaseClient.js).

## Related tests

See [tests/OverviewMetrics.test.jsx](../../tests/OverviewMetrics.test.jsx) for dashboard metric coverage.
