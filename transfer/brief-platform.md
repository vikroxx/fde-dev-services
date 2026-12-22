# Platform fixes for release 1.0.9 (repo: acuity-objectstack, branch release/1.0.9)

Work only in this repository. Do NOT change Agent Hub (a separate service). Do NOT commit or push; leave the changes in the working tree. Do NOT run acuity/scripts/release.mjs. For each fix add or update tests next to the code, run them, and at the end report: files changed, tests run and their result, anything you could not do.

## 1. The agent may push when the builder asks (starter rules)
Today `acuity/starter/_cursor/rules/acuity-ground-rules.mdc` and `acuity-front-door.mdc` (and possibly skills under `acuity/starter/_cursor/skills/` or `acuity/starter/AUTHORING.md`) tell the agent that pushing to dev is reserved for the builder, so the agent refuses and hands the builder `pnpm acuity:push`.
New rule (replace the old one everywhere it appears, same plain style):
- The builder may run `pnpm acuity:push` themselves, or ask the agent to push.
- When the builder explicitly asks, the agent runs `pnpm acuity:push` itself. Never on its own initiative, never with `--force`, never a raw `git push`.
- It waits until the push finishes, then tells the builder in plain words: each step's result, what was carried to dev (agents, data access, mappings, workflows, pipelines), the live URL and commit, or why it failed.
- If the factory run failed for an infrastructure reason (for example `API rate limit exceeded`), say so and offer to run the push again later. If it failed for an app reason, propose the fix and ask before pushing again.
Also check whether `acuity:push` itself (packages/plugins/plugin-acuity-host/src/app-cli.ts or similar) refuses to run when started by an agent (for example by looking at an environment variable). If it does, allow it.

## 2. `pnpm agent options` says a base is ready when Agent Hub refuses it
`pnpm agent options` (packages/plugins/plugin-acuity-host/src/agent-cli.ts) printed `base: codex (Codex, ready)`, but on Dev Agent Hub refuses the codex driver when its tool policy is on; the agent step failed at run time. It also listed claude-code's default model (claude-sonnet-5.5) as "not available" without saying which model to set.
Fix on the platform side only: find where "ready" comes from. If Agent Hub's responses say which drivers or bases its tool policy allows (look at what the client already receives), mark refused bases as not usable with the reason. Whatever Agent Hub exposes, make `acuity:check` / `pnpm agent test` (or the agent asset sync) fail early with a clear message when an agent's `base` is one Agent Hub refuses, instead of the workflow failing at run time. When a base's default model is unavailable, print which available model to set as `default_model`.

## 3. The app card's "Data access" dialog contradicts itself
On the front door, app card → Data access showed: "No data access is approved yet. A builder asks for datasets with Request data access." and below it "equities_fundamentals: approved, maximum data age 720 hours (request dar_…)". The dataset was approved but the request had not been applied (no grant written yet).
The text is built in packages/plugins/plugin-acuity-front-door/src/laptop.ts. Make the summary describe the real state:
- applied grant: what the app reads;
- datasets approved but the request not applied yet: say they are approved and the grant is being written; if it stays like this, request data access again (from 1.0.8 the front door finishes such a request when asked again or when it starts);
- pending datasets: waiting for a CDM governor;
- refused datasets: refused, with the reason.
Never print "No data access is approved yet" when any dataset is approved. Add cases to laptop.test.ts.
