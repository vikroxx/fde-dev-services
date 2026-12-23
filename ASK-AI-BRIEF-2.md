# Brief 2: one Agent Hub session per conversation, Windmill file outputs, chip wrap

Same folders, branches and rules as ASK-AI-BRIEF.md: no commit, push, version change, new dependency or server start. Read the code first; keep existing guards. Every numbered point needs a test. Finish by appending "Part 2" to ~/dev/ASK-AI-REPORT.md with real command output, open points, and anything you could not do.

## D. Ask AI: one Agent Hub session per conversation (plugin-acuity-assistant)
Today each message is a new POST /v1/responses with the last 12 messages pasted in, so each message is a new session and trace. Agent Hub already continues a session through `previous_response_id` (docs/RESUME.md on branch feature/fde-agenthub-next in ~/dev/agenthub-latest-dev; read with `git show`, never change that repo or switch its branch).
1. HarnessRouter.answer takes an optional previousResponseId and sends previous_response_id.
2. The conversation stores, server side only, the last completed response id, harness id and an access fingerprint: hash of the sorted allowed objects, caller identity and role, agent instructions and model. No route may return these to the browser. Old conversations without them must load.
3. A continued turn sends the header, instructions and the new question, not the pasted history. The per-turn read grant and x_hr_mcp_turn_binding stay fresh on every turn.
4. The instructions say: read again every record or document you rely on; results from earlier turns are not evidence. An answer with no read in this turn keeps today's refusal behaviour.
5. Start a new session, with the pasted history as today, when: there is no stored id; the fingerprint or harness changed; the turn is regenerate-message (the old session holds the rejected answer).
6. If Agent Hub says the session is lost or unknown (404, or 409 / x_hr_resume_lost), retry once as a new session with pasted history and a different Idempotency-Key, only if nothing was read or answered yet. Other errors are not retried.
7. Store the new response id in the same save as the answer. A failed, stopped or timed-out turn clears the stored id, so the next turn starts clean.

## E. windmill_job: file outputs (connector-windmill, shared writer, editor, starter)
Agent steps can declare an output `type: "file"`; windmill_job cannot. Make it a complete platform feature with the same meaning.
1. One shared governed file writer used by both step types. Move governedFileWriter from plugin-acuity-assistant/src/agent-files.ts to a package both may depend on, or inject it as the file reader is injected. No copy. Agent steps behave as before.
2. Contract: outputs may declare { type: "file", required? }. The script returns for that key the same object shape filesFrom sends in (name, mime type, base64 content; use the exact existing keys). The step output becomes the sys_file id, ready for a Field.file in the next update step, as for agent steps.
3. Limits: 5 files, 10 MiB each, 16 MiB total, checked before decoding; strict base64; safe file name; refuse executable, script, HTML and SVG types. Bound the job result read itself so a huge result cannot exhaust memory. Clear errors name the output key.
4. File content never enters run variables, run history, logs or error text.
5. Retry safe: a poll, restart or resume that finishes the same run, node, visit and output twice must not create a second file. If a later output fails, remove files already saved by that attempt.
6. The file's owner and organisation follow the run, as for agent steps. Check that a file saved by a system run and set on a record's Field.file downloads for a user who can read the record and is refused for one who cannot.
7. Workflow validation (pnpm workflow, acuity:check) and the Studio step editor accept and offer the file type for windmill_job outputs, as they do for acuity_agent.
8. Starter guidance: document it with one short worked example (Python script returns a docx, the workflow saves it on the record). Correct platform-apis.md, which wrongly says files cannot go into a windmill_job; filesFrom does that.

## F. Citation chip (ui-1011)
A chip must not wrap alone to the next line or leave a gap before the punctuation after it: keep it with the word before it.
