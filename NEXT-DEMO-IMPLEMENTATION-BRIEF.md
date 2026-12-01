# Next demo: implementation brief (app workspaces, Ask AI, View as, Workflows)

For: the platform Cursor agent on the work Mac (Claude Opus 5.5, effort High), in the platform window (`~/dev/frontdoor/platform`).
Save this file as `~/dev/frontdoor/NEXT-DEMO-BRIEF.md` and keep a running report in `~/dev/frontdoor/NEXT-DEMO-REPORT.md`.

## Ground rules (read first)

- **Local only.** Build and test on the emulated cloud (`acuity/cloud/acuity-cloud.sh`) and the laptop app. Don't touch Azure, afe-gitops or anything remote.
- **No push, no merge, no PRs.** Commit locally on the new branches named below. One commit per logical step, each with a clear message. Never rewrite or reset anyone else's branch. Leave uncommitted changes you didn't make alone.
- Commit trailers: the platform repo's commit hook refuses model names in `Co-Authored-By`. If you add a trailer, use `Co-authored-by: Cursor <cursoragent@cursor.com>` (it'll be stripped before any push).
- **Security-sensitive commits** (Agent Hub identity and ownership, the read connector's binding → user mapping, impersonation): put `SECURITY: needs human review` in the commit body. Don't weaken any wall beyond what's specified here. Everything new is fail-closed.
- **Browser checks are done by hand by the operator, not by you.** Don't use Playwright or browser automation for end-to-end checks. Run unit and integration tests, builds and CLI or `curl` checks yourself.
- You may run `acuity/cloud/acuity-cloud.sh down|up|status` and `acuity/scripts/fde-update.sh <app>`. Log what you ran and the result in the report.
- If you're blocked on a business or product decision, write it under "Questions" in the report, pick the most conservative option, and carry on.
- Work phase by phase (1 → 4). After each phase, update the report with commits, test output and open issues before starting the next.

## Agreed scope (decided by Jasdeep, 2 Dec)

1. **One Agent Hub workspace per app per environment** (`local`, `dev`). The FDE sees that app's agents, harnesses and task history in **Agent Hub's own console screens**. No custom agent tabs or agent viewer.
2. **A default Ask AI agent (`ask-ai`) in every app workspace.** Each Ask AI turn runs as the **app user or persona** (identity carried per turn). Keep the model and harness setup exactly as today; **no LiteLLM change**.
3. **App users never see or get Agent Hub**; only FDEs (builders) do. The FDE can read every Ask AI conversation in the app's workspace.
4. **Local-only "View as persona"** for the FDE, with no logout. **Ask AI works only while viewing as a persona** (the FDE isn't an app role). No extra audit logging. **Never in dev.**
5. **Workflows UI:** **remove our Acuity "Workflows" studio panel** and **rename ObjectStack's "Automations" to "Workflows"**. Runs already show under Automations. Nothing else changes there.
6. **Workflow Definition panel** (YAML/JSON beside the diagram, synced both ways) and the **Interfaces ↔ workflow process panel**, both **ported in full** from Sumanjit's code. No simplified rewrite.

**Out of scope:** the agent viewer and provenance, LiteLLM, a separate local workspace for each of two FDEs, persona switching in dev, migrating old chats.

## What's there today (verified read-only, 2 Dec)

- **Agent Hub fork:** `~/dev/agentfleet-enterprise-agenthub`, branch `feature/agenthub-embedded-integration` @ `526f00780`, cut from upstream `dev` on 30 Oct (`e40723eda`). Upstream `origin/dev` is 130 commits ahead.
  - `overlay/gateway_ext/identity.py:150` `workspace_of(org, member) = "u-"+hash`; `:504` sets `ident["workspace"]` from that for non-admins.
  - `upstream/gateway/app.py:4768 _key_scope(p)`: an **API key held to a workspace** lists and stamps only that workspace (`via == "api_key"`). Used by `list_harnesses` (`:18750`, member-agnostic within the workspace) and traces (`:4591`).
  - `overlay/gateway_ext/harness_owner.py`: custom harnesses are owned by their creating member (`user` scope) or are admin-promoted `org` scope. Others get a 404, **including in the harness list** (choke points `_harness_in_reach`, `_turn_harness_owned`, `_vg_list_by_org("Harness", …)`).
  - `overlay/gateway_ext/session_owner.py` (`_list_member`, `mode()`): `GET /v1/sessions` and `/v1/traces` list **only the caller's own sessions**. `X_HR_SESSION_OWNER=enforce` can't be turned off (`overlay/settings.py require_session_owner_enforce()`). `overlay/gateway_ext/runtime.py:110 sees()` does the same wall.
  - Our commit `526f00780`: **turn binding**. `metadata.x_hr_mcp_turn_binding` (`tb_` + 64 hex) per `/v1/responses` turn is forwarded only to MCP servers with `turn_binding: true`, as `X-HR-Turn-Binding`.
  - API turns write history: `_resp_execute` → `_write_running_card` / `_trace_finalize`, indexed `idxh/` `idxm/` `idxw/`.
  - Console harness page: `upstream/ui/src/app/(app)/harnesses/page.tsx:229-230` ("Your harnesses" = non-builtin rows from the server; "System harnesses" = out-of-box). `lib/revamp-data.ts` (`/api/harness/v1/traces?harness=…`).
  - Upstream commits to borrow: `0617a837e` (S-42 admin Studio Spaces, `X_HR_ADMIN_SPACES`, patch `0196-S-42-console-forwards-the-open-Space-to-the-identity.patch`), `1565f23f5` (S-43 strict Default Space, patch 0197), `2cd745520` (switcher lists My Workspace). A trial `cherry-pick -n`: 0617a837e conflicts only in docs, `overlay/seams.py` and `patches/series`, and patch 0196 applies cleanly to our `upstream/`. The other two depend on it and conflict in `identity.py`, `settings.py`, `env_allow.py`, `seams.py` and tests. Port them **in order**, resolving by hand and keeping upstream's names.
- **Platform:** `~/dev/frontdoor/platform`, `feature/front-door` @ `a75c4cf9f`.
  - `packages/plugins/plugin-acuity-assistant/src/agent-principals.ts`: members `build` = `os:<app>:<org>:<user>` (the builder's own workspace), `chat` = `…:chat` (runs that user's assistant, with a read connector created with `turn_binding: true`, `:247-251`), and per app `flow` = `app:<app>:<org>` (owns releases and runs workflow agent steps). Keys come from the provisioner, or the broker `minter` on a laptop. `memberScope` = the environment key.
  - `agent-releases.ts`: publish copies a builder harness into an immutable snapshot owned by the flow member.
  - `read-mcp.ts`, `read-connector.ts`, `hub-gateway.ts`, `console-pages.ts`, `history-*.ts`, `conversations.ts`, `knowledge-tools.ts`.
  - `plugin-acuity-host/src/index.ts:284-288`: embedded Agent Hub consoles, gated by `app.builders.capability`. `:101 HOST_FEATURE_FLAGS`.
  - Workflows: `plugin-acuity-host/src/workflow-versions.ts` registers published versions on the native engine (`engine.registerFlow`, names `<base>_v<n>`), plus `workflow-authoring*.ts`, `workflow-*.ts`.
  - Impersonation already exists: `packages/plugins/plugin-auth/src/admin-impersonate-endpoint.ts`, `impersonation-bearer-rotation.ts`, `sys_session.impersonated_by` (`packages/platform-objects/src/identity/sys-session.object.ts:228`).
  - Pins: `acuity/compat.json` → `services.agentHub` (image `localhost/agentfleet-enterprise-agenthub:<upstream>-<ours>`, `source.commit 526f00780…`), `ui` (acuity-objectstack-ui `acuity/platform` @ `3b49032906…`). Console build: `pnpm objectui:build` / `objectui:bump` / `objectui:refresh` (`scripts/build-console.sh`, `scripts/bump-objectui.sh`). The checkout in use: `.cache/objectui-3b49032906f6`.
- **Console (acuity-objectstack-ui @ `3b49032906`):**
  - `apps/console/src/acuity/`: `IntegrationComponents.tsx:89-90` registers the **Workflows** studio panel (`registerStudioPanel({key:'workflows', label:'Workflows'…})`), `WorkflowStudio.tsx`, `WorkflowDraft.tsx` (they use `FlowPreview`/`FlowNodeInspector` from `@object-ui/app-shell` with an ObjectStack `FlowDefinition` via `/api/v1/acuity/workflows`), `EmbeddedAgentHub.tsx`, `AgentHub.tsx`, `AgentExecutions.tsx` (our "Published versions / Workflow executions" strip), `ProcessPanel.tsx`, `ProcessList.tsx`, `AcuityAssistant.tsx`, `assistantApi.ts`, `agentHubApi.ts`.
  - `packages/app-shell/src/views/studio-design/StudioDesignSurface.tsx:173` `{ key: 'automations', label: 'Automations' }`, `:3758-3803` `AutomationsPillar`, plus i18n in `packages/app-shell/src/views/metadata-admin/i18n.ts`.
- **Sumanjit's code:** a temp clone at `/tmp/afe-platform-review.upsM/repo` (`MAKnowledgeServices/agentfleet-enterprise-platform@dev`, `b4566490`). Vendored object-ui at `objectstack/v1.0.0/object-ui/`.
  - `packages/app-shell/src/views/metadata-admin/previews/FlowDefinitionPanel.tsx` (146 lines)
  - `packages/app-shell/src/views/studio-design/process/ProcessPane.tsx` (241) + `ProcessPane.test.tsx`
  - `packages/app-shell/src/views/studio-design/ProcessPanel.tsx` (454), `process-view.ts` (125), `process-bridge.ts` (97), wiring in `StudioDesignSurface.tsx` (+ `StudioDesignSurface.processPane.test.tsx`)
  - Server side: `objectstack/v1.0.0/objectstack/packages/plugins/plugin-acuity-host/src/process-links.ts` (70), `workflow-authoring.ts`
  - Per-app examples: `app/src/packages/credit-paper/process/ui-map.ts` (157), `trace.ts`, `ops.ts`; `app/src/packages/afe-axos/workflows/{ui-map,process-links}.ts`
  - Tests: `app/tests/afe/{ui-map,process-links,workflows,workflow-compat}.test.ts`
  - If the temp clone is gone: `gh repo clone MAKnowledgeServices/agentfleet-enterprise-platform /tmp/afe-platform-review/repo -- --depth 1 -b dev`

---

## Phase 1: Agent Hub fork

New branch `feature/app-workspaces` from `feature/agenthub-embedded-integration`.

**1.1 Port upstream Spaces.** Bring in `0617a837e`, `1565f23f5` and `2cd745520` in that order, resolving conflicts by hand: docs, `seams.py`, `patches/series`, `identity.py`, `settings.py`, `env_allow.py`, tests. Keep upstream flag and header names. Run the tests those commits add or change.

**1.2 Members pinned to a workspace.** Let the provisioner mint a member key **pinned to a workspace**: a `workspace` field on the key record, set only by the provisioner and stripped from any client request as in `StripTrustedIdentity`.
- `identity.py:504` resolves `ident["workspace"]` from the pinned value when present, otherwise from `workspace_of(org, member)`, unchanged.
- The pinned workspace must exist in the Spaces registry (fail closed otherwise).
- `_key_scope` then narrows lists to it automatically.
- Mint paths: `ext_p0.issue_key`, `member_keys._issue`, and the provisioner HTTP route the platform calls.

**1.3 Provisioner routes for app workspaces.** All of these require the provisioner (org admin) key:
- Create a Space (id `app-<slug>-<env>`, display name `<App name> · <env>`).
- Mint, list and revoke member keys pinned to it.
- Delete a Space, which deletes its harnesses, connectors, keys and sessions, or marks them unreachable, then revokes keys.
- Document the routes in `docs/api/openapi*.json` like other routes.

**1.4 The FDE can read the whole workspace.**
- `harness_owner.py`: add a **`workspace`** scope next to `user`/`org`.
  - A harness created by a member whose key carries `workspace_owner: true` (the platform sets this for the app's **flow** member) is stamped `workspace` scope + its workspace.
  - Every member **pinned to that same workspace** can list it, read it and read its sessions or traces.
  - Only the creating member can edit, delete, upload to, or **run** it. FDEs don't run the flow member's harnesses directly.
  - Everything else is unchanged: `user` harnesses stay private to their creator, `org` is unchanged.
- `session_owner._list_member` + `runtime.sees()`: a member whose key carries `workspace_reader: true` (set for FDE build members) lists and reads **every session in its own pinned workspace**, read-only: card, trace, events and output. No continuing, posting to, or deleting another member's session. No reading outside its workspace.
- Unit tests:
  - Two FDE keys plus a flow key in one workspace: the FDE lists and reads the flow harness and its sessions; the FDE can't edit or run the flow harness.
  - A key in another workspace sees nothing.
  - A non-reader member sees only its own sessions.
  - A client-sent `workspace`, `workspace_reader` or `workspace_owner` is ignored.

**1.5 Shared Ask AI harness with turn binding.** Confirm that one `turn_binding: true` connector on one harness serves concurrent turns with different bindings, each forwarded only for its own turn. Add a test with two concurrent bindings on one harness. `…/test` and `…/tools` (no turn) must not break or leak.

**1.6 Build the image locally**, the way `acuity/compat.json` names it (see how `acuity/cloud` builds it from `services.agentHub.source`). Record the new commit and image tag for Phase 2. Don't change the pins yet.

`SECURITY: needs human review` on 1.2–1.4.

## Phase 2: Platform

New branch `feature/app-workspaces` from `feature/front-door`.

**2.1 Workspace lifecycle** (front door + `plugin-acuity-assistant/agent-principals.ts`; laptop broker mint path too)
- New app → create Space `app-<slug>-local`.
- First push to dev (emulated dev env locally) → `app-<slug>-dev`.
- App removal → delete both.
- Members:
  - The **flow** member is pinned to the app-environment workspace with `workspace_owner: true`.
  - Each FDE's **build** member is pinned to the same workspace with `workspace_reader: true` (one workspace per app, shared by FDEs).
  - Remove the per-user **chat** member path (replaced by 2.3).
  - App users get **no** Agent Hub member.
- The broker `minter` (laptop) must pass the pinned workspace and flags, so a laptop and the cloud agree.

**2.2 Copy platform assets into the workspace.** At creation, copy in the platform's agent templates, including the Ask AI template (`PrincipalOptions.assistant.template`), as ordinary harnesses with **no "platform" label in the name**. Record where each came from only in metadata, for a later refresh.

**2.3 Default `ask-ai` agent (option B)**
- At workspace creation, create one `ask-ai` harness owned by the flow member, from the app's `.objectstack/assistant.harness.json` plus the platform template. Attach the read connector with `turn_binding: true` and the `dk_*` knowledge tools where they're wired today. Re-version it on each build or push, like other agents. Same model, base and harness behaviour as today.
- **Each Ask AI turn:**
  1. The host checks that the caller has an **app role**. The FDE has none unless View as is active (Phase 3).
  2. It mints a fresh `tb_…` binding and keeps `binding → { userId, personaId?, role, expiresAt }` server-side for the turn's life.
  3. It calls `/v1/responses` with the **flow** member key + `metadata.x_hr_mcp_turn_binding`.
- `read-mcp.ts` / `read-connector.ts`:
  - Resolve `X-HR-Turn-Binding` to that user or persona.
  - Apply **their** permission sets, field rules, sharing and `{current_user_id}`.
  - Refuse a missing, unknown or expired binding (401).
- **History header:**
  - Each Ask AI turn's input starts with one line: `[Ask AI · <App> · as <persona or user> (<role>) · <time>]`.
  - Each workflow agent step's input starts with `[Workflow <name> v<n> · step <step label> · record <record label> · started by <user>]`. Find where workflow agent steps call Agent Hub and make them use the flow key in the app workspace.
- The app keeps its own Ask AI chat history for the end user (`conversations.ts` / `history-*.ts`), unchanged for users.

**2.4 Agent Hub tab = the native console**
- `EmbeddedAgentHub.tsx` + the host gateway (`hub-gateway.ts`, `console-pages.ts`) open the console with the FDE's **pinned build key**, so it lands in `<App> · local` (or `· dev`).
- Remove our strip: `AgentHub.tsx` "Published versions", `AgentExecutions.tsx` "Workflow executions". **Keep only the Publish control, in local** (Agent Hub has no per-app publish, only an admin org promote). In dev the tab is the read-only console.
- Agent Hub stays gated to builders (`app.builders.capability`). Check that app users get no tab and no route.

**2.5 Bump `acuity/compat.json` `services.agentHub`** to the Phase 1 commit and image.

Tests: unit tests for 2.1–2.4, especially:
- binding → user resolution
- refusal without a binding
- no Agent Hub member for app users
- pinned workspace on both mint paths

`SECURITY: needs human review` on 2.1 and 2.3.

## Phase 3: Local "View as persona" (platform host + console)

- **Host:** enabled only when the app runs in Build-locally/laptop mode (dev ignores it, and the route doesn't exist there) and only for a signed-in FDE (builder). An app-host setting turns it off; it defaults to on locally.
  - Add a local-only `POST /api/v1/acuity/view-as { personaId }` and `DELETE` that start or stop an impersonation session for **this app's test personas only**, reusing `admin-impersonate-endpoint.ts` / `sys_session.impersonated_by` but **without requiring admin**.
  - Find how laptop apps define test personas (records show e.g. "analyst-amy (test persona)") and reuse that.
  - If a role has no test persona, create one on first use in the local app database.
  - No extra audit logging beyond what impersonation already records.
- **Ask AI gating:**
  - The FDE without View as: the Ask AI panel shows "View as a persona to use Ask AI" and the API refuses.
  - With View as: the binding carries the persona, so the connector enforces that role.
- **Console:** an FDE-only header menu `View as ▾` listing each app role with its test persona, plus a banner `Viewing as <persona> (<role>) · Exit`. Switching reloads data and keeps the FDE session underneath.
- **Tests:**
  - The route is absent in dev mode.
  - A non-FDE caller is refused.
  - A persona outside this app is refused.
  - `{current_user_id}` resolves to the persona.
  - The approval chain can run as two personas without signing out.

`SECURITY: needs human review` (impersonation without admin, local only).

## Phase 4: Console Workflows UI (acuity-objectstack-ui)

Work in the UI source that `scripts/build-console.sh` / `bump-objectui.sh` use. Branch `feature/next-demo-workflows` from the pinned commit `3b49032906`. Bump `ui.commit` in `acuity/compat.json` at the end and rebuild with `pnpm objectui:refresh`.

**4.1 Remove the Acuity Workflows panel and rename Automations → Workflows.** Stop registering the Workflows studio panel (`IntegrationComponents.tsx:89-90`) and remove its nav entry. Leave `WorkflowStudio`/`WorkflowDraft` files unused or delete them, whichever keeps tests green; say which in the report. Relabel ObjectStack's Automations pillar, rail, headings, empty states and i18n strings to **"Workflows"**. The route key stays `automations`. Fix any links or tests that expect the old labels.

**4.2 Definition panel.** Port `FlowDefinitionPanel.tsx` and its tests and mount it beside the flow canvas in the renamed Workflows pillar (the `AutomationsPillar` → `FlowPreview` path), as Sumanjit's sits beside the designer canvas. Behaviour as in his file header:
- read-only YAML or JSON (the choice remembered per browser)
- each step and connection is a foldable block
- fold one or all, search by id, kind or label, copy all
- clicking a block selects and pans to it on the canvas; selecting on the canvas unfolds and scrolls to its block
- problems marked

Add the `yaml` dependency if it's not already in the workspace.

**4.3 Interfaces ↔ workflow process panel.** Port `studio-design/process/ProcessPane.tsx`, `ProcessPanel.tsx`, `process-view.ts` and `process-bridge.ts`, their tests, and the wiring in `StudioDesignSurface.tsx` (Interfaces → Run → Process).
- The running page reports its record and actions over `flowui:*`. The pane reads the record's trace, draws the run on the flow canvas, outlines the nodes of the button under the pointer and the buttons of the selected node, and lists actions and steps as they happen. Read-only.
- **Server side (platform):** port `process-links.ts` into our `plugin-acuity-host` and work out the step ↔ action links **from the published workflow definition by rule** (the way their `ui-map.ts` derives them), not from a per-app hand list. Use our workflow node conventions: check `workflow-versions.ts`, `workflow-authoring.ts` and the node kinds our apps use (start, approval, agent step, Windmill step, waits).
- Provide whatever trace endpoint the pane needs from our native-engine runs (`acuity_workflow_run`). Port their tests (`process-links.test.ts`, `ui-map.test.ts`, `ProcessPane.test.tsx`, `StudioDesignSurface.processPane.test.tsx`), adapted to our node kinds.
- Add a rule to the FDE app-building Cursor skill (platform repo, wherever the app skills live) so generated apps name page actions and buttons consistently with workflow steps, keeping the derived links accurate.

Run the UI test suites you touched and the console build.

## Phase 5: Bring it up and prove it (CLI parts only; the operator does the browser checks)

1. `acuity/cloud/acuity-cloud.sh down && acuity/cloud/acuity-cloud.sh up --dk-source ~/dev/frontdoor/dk`, then `status`: everything healthy, including Agent Hub on the new image and the console on the new UI pin.
2. Using the provisioner / Agent Hub API with `curl`, prove for a **new test app** created through the front door:
   - Space `app-<slug>-local` exists.
   - The flow member and the FDE build member are pinned to it.
   - `ask-ai` and the copied templates are present.
   - The FDE key lists those harnesses.
   - A flow-run session is visible to the FDE key and not to a key from another workspace.
3. Write in the report the exact click-path for the operator's browser checks:
   - the Agent Hub tab showing non-zero harnesses
   - a workflow run appearing in history with the header
   - Ask AI hidden for the FDE, then working under View as → analyst with the analyst's limits, and shown in history as `as analyst-…`
   - the approval chain through View as
   - a plain app user with no Agent Hub tab
   - push to the emulated dev env (separate `app-<slug>-dev`, read-only, no View as)
   - Workflows tab only, with the Definition panel synced
   - the Interfaces process panel
   - app removal cleaning up both Spaces
4. Don't remove or reset existing local apps, users or D&K data beyond the test app you create. If an existing local app needs `fde-update.sh` to pick up the changes, list it in the report instead of running it.

## Report (`~/dev/frontdoor/NEXT-DEMO-REPORT.md`)

Keep a status table at the top: item, done / partial / blocked, commit SHAs per repo and branch, tests run with pass/fail counts. Then:
- deviations from this brief and why
- Questions (decisions you made conservatively)
- the security-review list (file and commit)
- the operator click-path from Phase 5