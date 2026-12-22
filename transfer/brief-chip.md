# Brief: platform version chip in the console header (release 1.0.10)

Repo: ~/dev/ui-109 (acuity-objectstack-ui). Start a new branch `feat/platform-version-chip` from `origin/release/1.0.5` (run `git fetch origin release/1.0.5` first). Do not push; commit on the branch when done and tell me the commit.

## Goal
Show the platform version in the header of the front door console, next to the "PREVIEW" pill after the "Agent Fleet" product name, on every page. Example: a small pill "v1.0.10" with a chevron. Clicking it opens a popover:

- Title: "Platform 1.0.10"
- One muted line: "Running on Dev · commit 85db3a2" (first 7 chars of the commit). Use the word Dev only if you can tell the environment; otherwise "commit 85db3a2".
- "What's new" heading, then the release's whatsNew list as bullets.

## Data
The front door serves `GET /api/v1/frontdoor/platform` (same origin, the user's session). Its response today:

```
{"success":true,"data":{"commit":"698d886613ad15679ba6597c0101c6955ff0645c","source":"/opt/acuity/tools","release":{"version":"1.0.9","whatsNew":["You can ask Cursor to push: ...","Pushes stop early when ..."]}}}
```

App consoles (laptop apps and app environments on Dev) do not serve that path. A laptop app serves `GET /api/v1/acuity/platform-update` (see `apps/console/src/acuity/platformUpdateApi.ts` and `PlatformUpdateDialog.tsx`, used by the avatar menu item "Check for updates" registered in `apps/console/src/acuity/IntegrationComponents.tsx`). Rules:

1. Try `/api/v1/frontdoor/platform`. If it answers with a release version, show the chip with that data.
2. Otherwise, if `/api/v1/acuity/platform-update` answers with the app's current platform version, show the chip with that version (popover: "Platform <version>", plus "Newer: <latest>" when it reports a newer one, and a button that opens the existing Check for updates dialog).
3. Otherwise show nothing. Never show an error in the header. Fetch once per page load (cache in memory), no polling.

## Where
Find the header that renders the product name "Agent Fleet" and the "PREVIEW" pill (likely in `packages/app-shell`). If the Acuity integration layer (`apps/console/src/acuity/IntegrationComponents.tsx`, which already uses `registerUserMenuItem`) has or can cleanly gain a header-slot registration, prefer that, so the chip lives with the other Acuity integrations. Otherwise make the smallest change to the header component. Keep the PREVIEW pill as it is.

## Look
Match the existing PREVIEW pill's size and tokens (same height, font size, radius); use the accent colour lightly (outline or muted fill). It is a button: keyboard reachable, `aria-label="Platform version 1.0.10, what's new"`, Escape closes the popover. Use the existing popover/menu component the header already uses. Works in light and dark themes. Plain English text, sentence case.

## Tests and docs
- Unit tests (vitest) for: front door data shown; fallback to platform-update; nothing shown when both fail; popover lists whatsNew. Run tests from the repo root with filters, e.g. `npx vitest run PlatformVersion` (running from package folders picks the wrong config).
- Typecheck the touched packages.
- Add a changeset in `.changeset/` (one line: "The console header shows the platform version; click it for what's new.").
- If a README or content/docs guide describes the header or "Check for updates", add one sentence there (English only).

## Do not
- Do not push, open a PR, or change other features.
- Do not add new dependencies.
- Do not change the backend; this is UI only.

When finished, reply with: the files changed, test results, and the commit hash.
