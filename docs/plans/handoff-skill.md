# Plan: `/handoff` — checkpoint, clear, and resume on the same workstream

Status: proposal, nothing implemented yet. Decisions taken so far are marked **Decided**.

## Goal

One step instead of "/clear, then pick the workstream by hand": the old session checkpoints and leaves a resume marker; after `/clear` the new session attaches to the same workstream by itself and starts on its first Next step.

## What is and is not possible

- A skill is a prompt for the model. It cannot run `/clear`, which is a client command. So the flow stays two typed steps: `/handoff`, then `/clear`.
- A fresh session does not act until the user sends a message. `SessionStart` can attach the workstream and inject instructions, but nothing runs until the first prompt. So the flow is three touches: `/handoff`, `/clear`, then any short message ("go"). **Decided:** the new session starts on Next steps once that message arrives.
- `SessionStart` for `/clear` carries a new `session_id` and nothing that names the old one (the design notes already say the desktop app reports `/clear` as `startup`). The marker therefore cannot be matched by session id; it is matched by folder, workstream and time. Section "Correctness" covers what that means.

## Flow

1. User runs `/handoff` (skill `claude/skills/handoff/SKILL.md`).
2. The skill does the existing "Before a /clear" steps: Next steps first lists what to do and which skills to load, links instead of copies, then `ctx checkpoint`.
3. The skill runs `ctx handoff <session>`. It refuses unless the draft has no unpublished edits and the last checkpoint passed lint; it writes the marker and prints one line: "Handed off `<slug>`. Type /clear, then send any message."
4. User types `/clear`, then any message.
5. `ctx hook start` finds exactly one valid marker for this folder, registers the new session on its workstream, consumes the marker, and injects: the workstream is `<slug>`, run `ctx show`, say in one line where the work stands, then do the first Next step.
6. If the first message is a real request instead of "go"/"continue", handle that request with the workstream attached and use Next steps only as context.

## Marker design

Location: `$CTX_HOME/.handoffs/<id>.json`, git-ignored like `.nudges/`. One file per handoff, never a single shared file, so concurrent handoffs cannot overwrite each other.

```json
{ "id": "<random>", "slug": "invoice-export", "cwd": "/path", "from": "<old session id>", "created": 1766000000 }
```

- `slug` comes from the old session's own registration (`cmd_current <session>`), never from a guess or from "last used in folder".
- Expires after 15 minutes by default (`CTX_HANDOFF_TTL`). Expired markers are deleted by the next hook run.
- Consumed with the existing lock (`acquire_lock`), by `mv` to `.handoffs/.claimed/`, so two simultaneous `SessionStart`s cannot both claim it.
- A second `/handoff` from the same old session replaces its earlier marker (same `from`).
- `ctx doctor` reports stale markers; `ctx handoff --cancel <session>` removes one.

## Correctness: which workstream does it continue on

Guarantees:

1. The slug is read from the registered session that wrote the marker. A handoff can only name a workstream that session was actually attached to, and that still exists.
2. The workstream was checkpointed and lint-clean at the moment of handoff (`ctx handoff` enforces it), so the new session loses nothing.
3. Attachment is never silent: the injected text names the workstream, and the new session's first line says so, with the one-line way to switch (`ctx register <session> <other>`).

Not guaranteed, and handled by falling back to the normal shortlist question instead of guessing:

| Situation | Behaviour |
| --- | --- |
| Exactly one valid marker for this folder | Auto-attach. |
| **Two or more valid markers for this folder** (two sessions handed off, or the same workstream twice) | No auto-attach. The shortlist is asked as today, with the marked workstreams offered first, in marker-age order, labelled "handed off N min ago". Nothing is consumed until one is chosen; the chosen marker is then consumed, the others stay for the other session until they expire. Two markers for the same slug collapse to one option. |
| No marker, or only expired ones | Today's behaviour (shortlist, last-used first). |
| Marker exists but the workstream was archived or deleted | Marker discarded, shortlist. |
| An unrelated new session starts in the same folder inside the TTL and takes the marker | Possible, since the marker is matched by folder. Mitigated by the short TTL, the visible attach line, and the fact that a second session started while a marker is waiting is the "two sessions" case only if another marker exists. Residual risk is accepted; the user sees the workstream name immediately. To tighten it, use the stricter option under Open questions. |
| Two sessions in different folders | Independent: markers are matched by `cwd`. |

Why not match the old session id: the hook payload does not carry it for `/clear`. If a later Claude Code version adds it (a `previous_session_id` or similar), the marker already stores `from`, so matching becomes exact with a one-line change.

## Changes

| File | Change |
| --- | --- |
| `claude/skills/handoff/SKILL.md` | New skill: the procedure above. |
| `bin/ctx` | New `handoff <session>` (+ `--cancel`); marker read/expire/claim helpers; `cmd_hook_start` consults markers before `unregistered_start_context`; `shortlist_instruction` takes marked workstreams as first options; `doctor` check; `.gitignore` entry for `.handoffs/` in the generated ignore list. |
| `install.sh` / `uninstall.sh` | Install and remove the new skill like `context`. |
| `claude/CLAUDE.md.snippet` | One bullet: when the user wants to clear, prefer `/handoff`. |
| nudge text in `bin/ctx` | Replace "tell the user to /clear" with "run `/handoff`, then tell the user to /clear". |
| `README.md`, `docs/design.md` | Document the command, the marker, the fallbacks and the three-touch flow. |
| `tests/ctx-test.sh` | Cases below. |

## Tests

- Handoff refuses with unpublished edits or lint errors.
- One marker: new session in the same folder is registered on the right slug and the marker is consumed once; a second start in that folder is not attached.
- Two markers, same folder, different slugs: no auto-attach; shortlist lists both first.
- Two markers, same slug: one option.
- Expired marker ignored and removed.
- Marker for another folder ignored.
- Archived workstream: marker discarded.
- Two concurrent `hook start` calls: exactly one claims the marker.
- `source` of `clear`, `startup` and `resume` behave identically.
- Subagent starts never consume a marker (existing `is_subagent_input` guard).

## Open questions

1. **Skill name.** A skill called `clear` would collide with the built-in `/clear`. Proposal: `/handoff`. Alternatives: `/ctx-clear`, `/wsclear`.
2. **Stricter matching.** Optionally require that the old session has ended before the marker is claimed (for example by checking that its transcript has not been written to since the handoff). That closes the "unrelated session takes it" gap but adds a dependency on transcript timestamps. Default in this plan: no.
3. **TTL.** 15 minutes assumed.

## Out of scope

Spawning a separate new session instead of clearing (option B from the discussion), and auto-attaching on every `/clear` without a handoff (option C).
