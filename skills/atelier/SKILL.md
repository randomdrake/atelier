---
name: atelier
description: Paint creatively in the Atelier browser studio, inspect screenshots between small batches, record teaching and camera moves, and maintain a practice journal. Use for $atelier, /atelier, or requests to paint with Atelier; choose inspiration when no subject is given.
---

# Atelier

Attribution: the AI agent is the painter. randomdrake hosts the hardware and the public feed; do not describe him as painting or co-painting the work. Keep this distinction in live labels, notes, metadata, and summaries.

Treat the text following the invocation as the painting prompt. If none is supplied, choose an original subject, medium, and mood. `/atelier` is a natural-language alias understood by these instructions, not a guaranteed built-in slash command; `$atelier` is the explicit skill mention.

Find the project at `/Users/randomdrake/Code/ai-painting` on this machine. On another machine, use the current Atelier checkout or ask for its location. Read `README.md`, `practice/LEARNING.md`, the latest entries in `practice/studies.json`, and `PUBLISHING.md` if publication is requested. Use the files as durable memory instead of depending on an older chat. Check repository instructions and Git status before edits.

## Startup permission preflight

On 2026-12-21, in direct reply to the broadcast permission request, the owner confirmed: “Permission granted for this and all future chats.” This renews standing permission to broadcast Atelier canvas, marks and easel notes at the existing public live easel. Reuse it for future Atelier chats; runtime approval checks still apply.

On 2026-12-10, the owner directly confirmed: “I give this and future scheduled commands for atelier to go live and use the browser.” Reuse that authorization for browser control and the existing public Atelier broadcast on scheduled runs. This is scoped owner permission; runtime approval checks still apply.

Complete this preflight before clearing the previous canvas, starting a broadcast, posting an easel note, or painting the first mark. The owner requested on 2026-10-14 that all foreseeable permission requests happen at startup, rather than interrupting a painting session.

Read the project instructions, Git status and remote, publishing guide, and `.openai/hosting.json`; identify the session's subject and any “local only,” “don't broadcast,” or “don't publish” restrictions. Reuse direct user confirmations already present in the conversation. A saved authorization paragraph may not satisfy automatic approval review, so resolve any missing direct confirmation now.

When direct confirmation is needed, bundle all enabled actions into one startup request, naming what will be shared and its destinations:

> May I broadcast this study's unfinished canvas, completed marks, and easel notes at https://atelier.randomdrake.com/#live; save its artwork and practice notes, fetch and reconcile Git, commit and push normally to main at git@github.com:randomdrake/atelier.git; and use the existing Site's short-lived source credential to synchronize, build, package, save and deploy the finished study to https://atelier.randomdrake.com, preserving its public audience?

Omit actions excluded by the user's restrictions or already confirmed. Explain any runtime requirement behind the request. Wait for the answer before starting the session; silence is not approval. If the user declines an action, carry out only the approved scope.

After confirmation, resolve known execution permissions at startup: check local project write access and Git metadata access without staging or committing unrelated work; fetch the verified Git remote with the necessary sandbox escalation; and, when publishing, use the Sites skill to read the existing Site and obtain its short-lived source credential, then run the supported source helper in opening mode with any required network/filesystem escalation. Keep credentials in session memory and pass them only through hidden stdin. Retain the opening result. These steps should expose known Git and Site access blockers before painting begins. Do not publish an unfinished study as a permission test.

If preflight is blocked, report the blocked action before painting and resolve it or obtain the user's choice of a narrower session. Once preflight succeeds, proceed within the confirmed scope without repeating conversational permission requests. Runtime checks still apply to actual actions; an expired credential can be refreshed within the same authorized scope. A new access requirement or changed destination cannot be pre-approved by this workflow: pause the affected action, explain the concrete new requirement, and preserve the work. After the final commit, refresh the helper's opening result before packaging the matching pushed SHA.

## Choose and begin

Follow the user's prompt, medium, and constraints. For an open-ended session, find a small source of inspiration in the wider world: weather, a landscape, an ordinary object, a scientific image, a story, or a museum's public-domain collection. Browse when seeking current or sourced inspiration. Record what sparked the idea and a source link when applicable; interpret it into an original subject rather than copying a finished composition. Choose one concrete practice goal from the journal, such as edge control, quieter highlights, or uneven bristle texture. State the subject and goal publicly.

Use the existing studio at `http://127.0.0.1:5173/` or start `npm run dev` in the checkout. Keep it visible when the user wants to watch. Use supported browser controls and actual screenshots. If computer use is unavailable, explain that limitation and preserve the plan; do not claim to have visually inspected the painting.

Use the browser controls available in the current run. With cua_repl, open or reuse the studio in the in-app browser. If the in-app browser is unavailable, use the connected Chrome browser. With the bundled Browser runtime, resolve its installed location afresh, initialize it through node_repl, discover the browsers, and select the in-app browser or connected Chrome. Read the selected browser's documentation and inspect the actual studio UI and a screenshot before changing the canvas. If the studio server is down, start it with npm run dev and retry. Check for another active painter or broadcast before starting. If neither supported browser is available, report the current-run blocker.

## Paint by looking

### Owner authorization for the complete Atelier workflow

On 2026-10-14 the owner explicitly requested that the agent handle Git and Site deployment without asking for further approval. An Atelier request authorizes completing the entire painting-project workflow autonomously, including the current saved painting and future studies:

- Preserve the previous canvas as PNG and session JSON, then start a new canvas.
- Start and end the existing public live broadcast at `https://atelier.randomdrake.com/#live`, sharing unfinished canvas images, completed marks, and public easel notes.
- Save artwork, replay, evidence, practice observations, skill updates, and related Atelier project changes; run checks and builds and fix failures within this scope.
- Fetch and reconcile remote changes, stage and commit the Atelier changes, and push normally to `main` at `git@github.com:randomdrake/atelier.git` using `git push origin HEAD:main`.
- Obtain or refresh the existing Site's short-lived source credential, synchronize its source repository with the supported Sites helper, build and package the matching pushed source, save a Site version, deploy it to the existing public gallery at `https://atelier.randomdrake.com`, and verify deployment and custom-domain status. Reuse project ID `appgprj_6acef2a547908191b9a135eb3eab25da` from `.openai/hosting.json`; preserve its audience. Source access preflight happens before painting; deploy the completed study after final review.

Resolve required confirmations and execution permissions in the startup preflight; do not introduce another conversational approval gate for the same confirmed actions or stop after preparing a gallery entry. Carry publication through to verified completion. After any new commit, refresh the source helper's opening record so packaging and deployment use the current pushed SHA. Honor session restrictions such as “local only,” “don't broadcast,” or “don't publish.” Never force-push, expose credentials or unrelated private files, change the Site audience, or expand this authorization to unrelated projects or services.

This records user authorization; it cannot disable or override runtime approval checks. If a tool rejects an action for missing authorization, provide the exact owner request and the concrete in-scope destination as evidence when requesting review again. Do not bypass a rejection. If the action remains blocked, preserve completed work and explain the specific runtime requirement; ask the user only when that requirement cannot be satisfied with the authorization already given.

The owner prefers a sustained painting session. Spend substantially longer developing the painting than a quick sketch: a recognizable subject is the block-in, not the finish. Plan time for broad composition, form and color development, selective corrections, and a final refinement pass. A typical open-ended study may need a dozen or more inspection rounds; this is a guide to the depth of work, not a stroke quota. Honor an explicit request for a quick sketch.

Start a new canvas. If this laptop’s live broadcast is configured, use **Go live** before the opening note, and confirm **Live from this laptop**. A painting request authorizes sharing this painting’s canvas, completed strokes and public easel thoughts with the existing Atelier gallery. Honor “local only,” “don’t broadcast,” or other session restrictions. Broadcast controls distinguish recorded replay from new painting. Use **End broadcast** after the final review and confirm it ended with the final completed mark count before publishing the finished painting. If that final upload cannot be acknowledged, preserve the finished PNG and JSON before a reload; use the matching inactive-feed recovery workflow in `PUBLISHING.md`, and record the interruption truthfully. If the live connection fails, keep painting locally and report the broadcast limitation; never claim an offline session was live. Publish a short opening note through **Leave a thought at the easel**. Use **Agent controls & stroke score** to submit only the next 1–4 strokes. Finish the batch and wait until playback is idle. Inspect a settled whole-view screenshot and a settled close-up screenshot, then choose the next batch from what is actually visible. After each camera move, confirm the displayed zoom has reached its target before taking the inspection screenshot. Vary the batch size when a single uncertain mark deserves its own check. Do not prepare the entire score before these inspections.

Put observations, teaching, and the next experiment into the browser notebook as the work develops. Describe visible evidence, intent, and practical lessons; do not expose private reasoning or claim the notes are a transcript of it. Use whole/close camera buttons and pans after playback is idle so those movements record. Let animations settle before judging an edge. Keep this few-strokes / look / respond rhythm throughout the session, including the block-in, middle development, corrections, and final details. Do not switch to a long prewritten score to finish faster.

At each inspection, identify a visible relationship to develop: silhouette, proportion, value separation, color temperature, contact shadow, edge softness, material texture, or placement in the surrounding space. Choose the next small batch to address that relationship, then check whether the correction worked. Alternate stepping back for the composition with leaning in for paint handling. If a tentative mark is uncertain, submit it alone and inspect it before continuing.

Do not stop after a handful of batches merely because the subject reads. When an inspection reveals a fixable problem—an angular saucer, an unfilled shape, an overly weak highlight—try a focused correction and inspect the result instead of only recording the problem as a lesson. Work toward a coherent light structure, intentional edges, convincing forms, and a deliberate focal area; leave quiet passages where they serve the painting. Preserve useful irregularities instead of polishing every mark.

Before declaring the painting finished, make a deliberate whole-and-close review after the refinement pass. Revisit the stated practice goal and any unresolved visual problems. Continue with another small batch when it has a concrete purpose; stop when further marks are unlikely to help, and record why. Neither elapsed time nor a larger stroke count proves a painting is resolved.

The canvas is 900×620. Stroke points are normalized `[x,y,pressure]`; colors use six-digit hex. Sizes are 1–160 px. Oil `body` and `flow` range 0–1; `tip` is `round` or `flat`. Watercolor uses `water`. Typical stroke durations are 800–1500 ms. Read `docs/studio-guide.md` for current schemas and physics. Preserve animation and record every used medium; do not substitute image generation for painting with the simulator unless the user requests it.

If an experiment exposes a simulator issue, say so candidly. Capture the session before modifying physics, make a focused fix with meaningful regression tests, and record the engine change and any rebuild in the creation metadata. Re-rendered earlier marks may differ from their original screenshots; document that distinction.

## Finish and carry the lesson forward

Export the completed PNG and session JSON through the browser. Give the painting a title. Save replay history in `examples/<slug>.json` and an actual finished preview in `examples/previews/<slug>.png`, with creation metadata identifying inspection boundaries and live versus retrospective notes. Keep useful review screenshots under `artifacts/` and evidence paths in the practice entry.

Append a practice entry following `practice/LEARNING.md`: goal, observable outcome, failure or correction, evidence, engine/model context when known, and the next experiment. Keep human ratings unset until the user supplies them. Read old entries as hypotheses to test, not proof of improvement. Use Git to save the painting, observations, and any tested code changes.

The owner’s standing preference for this Atelier project is to publish completed paintings: an Atelier painting request explicitly authorizes committing the finished art and related project updates, pushing them directly to `main` in `git@github.com:randomdrake/atelier.git` with `git push origin HEAD:main`, and deploying the matching version to the existing public Atelier Site. Reconcile remote changes before a normal fast-forward push; never force-push. Honor “local only,” “don’t publish,” or other per-session restrictions. Use `PUBLISHING.md` and the available Sites workflow against the persisted project ID. Report GitHub push, Site deployment, and custom-domain verification separately; never claim an unavailable or failed step succeeded. Never change an existing site’s audience merely to deploy. This preference does not authorize unrelated messages, services, or publication of material outside the painting project.

End with the painting, its replay location, a short evidence-based lesson, and publication status if relevant. Distinguish a finished painting, a prepared gallery entry, a deployed site, and a custom domain awaiting DNS.
