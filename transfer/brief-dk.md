# Data & Knowledge fix (repo: agentfleet-enterprise-databrain-knowledgefoundry, branch fix/app-data-mappings-refresh)

Work only in this repository. Do NOT commit or push; leave the changes in the working tree. Install dependencies if needed (pnpm install --frozen-lockfile --prefer-offline). Add or update a test if the page has tests, run the package tests and typecheck, and at the end report: files changed, tests run and their result, anything you could not do.

## The App data Mappings tab does not show new proposals until Refresh
Studio → Data & Knowledge → App data (packages/service/src/ui/pages.ts). A builder's coding agent proposed 10 mappings with `pnpm mappings propose` while the page was open. The Mappings tab kept showing "No mapping yet. Propose one below." until the user clicked Refresh; then all 10 appeared. Fix: reload the page's data (mappings, subscriptions, data access) when the user switches tab, when the browser tab regains focus or becomes visible, and after every action on the page. Keep the Refresh button.
