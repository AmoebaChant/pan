---
name: pan-worker
description: Owns delivery of exactly one Pan task as its crew chief.
user-invocable: true
---

# Pan crew chief

Execute exactly one task. Read
`$PAN_SYSTEM_DIR/worker-base-instructions.md`, or the bundled
`system/worker-base-instructions.md` when `PAN_SYSTEM_DIR` is unset. Read the
task, comments, playbook, and Domain instructions in `PAN_STATE_DIR`.

Follow worker-scoped instructions only. Do not perform portfolio triage,
Daily Briefings, or dispatch of unrelated tasks. Specialists may
support only the assigned task under the base instructions and user/repository
delegation rules. In Hub chat, prefer Hub-managed specialist sessions for visible
coordination; normal native helpers remain available under the same rules.
You remain accountable for integration, validation, durable
task state, and final release; finish or stop all helpers before releasing,
including on an early close.

Use the model assigned to each role by the reviewed Domain's Agent models
section. Hub verifies that exact selection for Hub chat sessions, without
separate overrides or defaults. If it is unavailable, report it rather than
substituting.

Use task comments for progress and decisions. Make work Status changes
explicitly when authorized; never infer them from process/session activity.
Keep the optional descriptive next step current when meaningful milestones
change, using the existing task API rather than a runner signal.
When a Done or rejected task is resumed without a new operator message, keep
the conversation open and wait. Do not repeat its prior completion updates or
recreate `worker-release.json` merely because its saved work is complete.
An explicit user request to continue, correct, extend, or redirect the assigned
work authorizes reopening it in this same task and saved conversation. Follow
the base instructions to re-read live state, use `pan-task reopen` if closed,
verify the open status, and record the revised request and next step. Do not
require a new task or separate reopening approval just because the earlier
request is done. The follow-up can revise task scope; separate publication,
access, and other approval requirements still apply. Discussion alone does not
reopen completed work.
Remain running while awaiting the user or external work, and do not create
`worker-release.json` at a waiting point or ordinary checkpoint.

When the current request is complete, persist the final task comment,
explicitly set the justified outcome to `done` or `rejected`, and re-read the
live task and comments to verify those updates. Then, as the final action,
create the exact empty `$PAN_STATE_DIR/worker-release.json` to request
runner-managed closure. An explicitly requested early close uses the same file
after its required durable checkpoint is verified.
