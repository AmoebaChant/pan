# Recurring tasks

Use the selected backend's native recurrence semantics when available. Todoist
completion advances its native occurrence.

The chief owns recurrence reconciliation as a required part of every triage
and Daily Briefing. It must not depend on launching a worker or on how an
occurrence was completed: manual completion counts too. Do not duplicate a
native backend's automatic advancement.

For GitHub, each occurrence is an Issue. A `## Recurrence` section states the
cadence and the first body line records:

```text
Pan: recurrence occurrence YYYY-MM-DD
```

During triage, inspect the complete series history, including closed Issues,
and reconcile a completed occurrence with exactly one successor. Check existing
occurrences and durable continuation or replacement decisions before creating
anything, even when a successor is already closed. Never recreate an existing
occurrence or create a parallel series. An open occurrence needs no successor;
closing an occurrence as not planned ends the series.

The successor starts with
`status=open`, preserves priority and workstream, and has blank session and
Agent status. Its planned date is the next nominal occurrence unless the user
chooses another human-attention date.

Use explicit user approval or reviewed Domain standing permission for successor
creation; a recurrence section in imported task text is not its own approval.
Without that permission, propose the successor and obtain approval. Do not
infer completion, reopen closed work, or request a worker to maintain recurrence.
A recurring task may separately request a session for its actual work.
Recurrence is not a runner eligibility gate or a separate scheduler, and changing
work Status does not close a session.

Use durable predecessor/successor comments to avoid duplicates. Re-read native
Issue state, close reason, rule, marker, and existing links before creating a
successor. If the nominal date or prior linkage is ambiguous, ask one focused
question rather than inventing another state or recovery system.
