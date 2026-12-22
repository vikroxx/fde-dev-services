# UI fixes for release 1.0.9 (repo: acuity-objectstack-ui, branch fix/release-1.0.9)

Work only in this repository. Do NOT commit or push; leave the changes in the working tree. For each fix add or update tests next to the code, run them (and the package typecheck), and at the end report: files changed, tests run and their result, anything you could not do.

## 1. Approvals Inbox: the side panel opens empty
apps/console/src/pages/system/ApprovalsInboxPage.tsx. As a CDM governor, clicking a row "Dataset of an app data access request" (record object acuity_access_item, record equities_fundamentals) opened the "Approval Request" side panel with only its title: no details, no buttons, nothing, for as long as it stayed open. Find why (for example the panel waits on a record fetch the approver cannot read, or an error is swallowed). Fix it so the panel always shows the request (process, record, requester, status, submitted, history) with Approve and Reject, and shows a short error line for any part it could not load, never a blank panel.

## 2. Approvals Inbox: a saved approval reported as failed
Bulk approve (tick a row, Approve 1, confirm) showed the toast "0 succeeded, 1 failed: equities_fundamentals" while the server was restarting, but the approval had been saved: after reload, All showed the row Approved. Fix the bulk decision handling: when a call errors, read that request's status again; if it is no longer pending and the decision is the current user's, count it as succeeded. Otherwise show the server's error message for each failed item (not only the record name). Refresh the list afterwards.

## 3. Studio flow designer: schedule trigger shown as "—"
For a flow that starts on a schedule (the bar above the canvas says "Trigger: schedule", cron "0 9 * * 1-5"), selecting the Start node shows Trigger "—" and under Cron schedule the warning "Kept, not in effect — its controlling field is off". The flow does run on its schedule. Make the Start node panel read the trigger type from where the flow stores it, so it shows schedule and the cron without the warning. The strings are in packages/app-shell/src/views/metadata-admin (i18n "Kept, not in effect").

## 4. Long decimals in list views
A number field without a declared scale (example: upside_pct = 27.301587301587301587…) shows every digit in grid/list cells. In list and grid cells only, show numbers that have no declared scale with at most 2 fraction digits (27.3). Keep the full value in forms, edit mode and exports. Fields with a declared scale keep their scale.
