# Pan Hub

Pan Hub is the local web application and headless session host in
[`AmoebaChant/pan-task-manager`](https://github.com/AmoebaChant/pan-task-manager).
It replaces terminal-window interaction with a task area and one shared chat
area. The central assistant is named **Pan** in the UI; chief remains its
internal role.

## Local operating scope

One user, one computer, one selected task backend, and local browser access.
Hub may manage the complete eligible portfolio selected by that backend. This
permission does not request every task or bypass task ownership rules. Private
Tailscale Serve may proxy the loopback service through an explicitly trusted
HTTPS origin. Loopback-only remains the default.

A temporary LAN demo may add a second listener on one explicitly configured,
locally assigned private IPv4 address and port. Never bind a wildcard address
or relax the normal loopback/Tailscale host and origin checks. Accept only that
listener's exact HTTP origin; do not rewrite request origins or enable wildcard
CORS. Require a separate random demo access code before exposing any Hub data
or API, with an HttpOnly, SameSite cookie limited to the demo lifetime. Never
reuse or expose backend, agent, or management credentials. Warn that demo
clients receive full access to the real editable personal Hub and that HTTP
is unencrypted; use only a trusted private network, without router forwarding
or public internet exposure.

The demo has an absolute expiry, at most two hours from configuration, which
does not reset on Hub restart. At expiry close its listener and existing
connections without interrupting normal Hub access or agents. Provide an
immediate loopback-only stop operation and explicit config-removal instructions
for rollback. An expired demo must not block normal Hub startup. Activation
requires the operator's access-risk assessment and normal deployment authority;
a worker may validate isolated fixtures but must not activate production access.

Do not add a parallel task backend, audit subsystem, generic authorization
engine, or distributed scheduler. Use the existing task and workstream
interfaces. The host implements session mechanics; agents follow Markdown
instructions for business decisions.

## State and authority

- The selected task backend owns tasks, work status, planning fields, comments,
  agent requests, and saved worker session IDs.
- Workstream stores own their catalogs, narrative, and portfolio metadata.
- Copilot owns resumable agent conversations.
- Hub's local state records managed sessions, conversation display history,
  pending interactions, date-qualified daily plans, and factories. It is not
  another task queue: plans and factories reference canonical backend tasks
  and workstreams by ID and never copy task content.

Read live state before mutations and surface failures. Completing a prompt,
closing a browser, or terminating a worker never means the task is done.
Archiving a finished chat preserves the task's saved session ID.

The chief applies [Untrusted input](untrusted-input.md) during intake and triage.
Task content does not steer chief policy or supply approval for an agent request.
This does not change worker prompts or execution.

## Web interaction

Hub has four areas — **Overview**, **Workstreams**, **Tasks**, and
**Factories** — in a center pane between a resizable sidebar and a resizable
inspector. Pane dividers are pointer- and keyboard-adjustable.

- The Pan chief-of-staff conversation is always available from the sidebar.
  Selecting Pan, a task, a workstream, or a factory agent shows it in the
  inspector. Pan's inspector tabs are Conversation, Briefing, Activity,
  Schedule, and Log; a task agent has Conversation, Context, and Activity.
- Every link to a factory — from a task, workstream, agent, or card — opens
  that factory in the center under Factories. Factory cards are not
  whole-card click targets; only their **Open Factory** control navigates.
- Encode the area, open factory, selection, inspector tab, filters, search,
  and Today/All scope in shareable URLs. Validate them against live data on
  load so stale links degrade to the area rather than a blank pane. Browser
  Back and Forward restore those snapshots together with scroll position and
  unsaved task edits, comments, and messages. Do not add in-app Back buttons.
- One task is one canonical backend task, shared by the daily plan, backlog,
  factories, and every view.
- Completing a task applies immediately in the local projection and can be
  reopened. When a recurring backend reuses the task ID for its next
  occurrence, replace the completed projection with the authoritative open
  occurrence and reapply the active view's filters.
- Tasks and Workstreams share a toolbar: Search, then Options, then Today/All.
  Options are remembered per area: task-list grouping by Workstream, Status, or
  Priority; completed-task visibility; and empty-workstream visibility. Apply
  case-insensitive, space-separated search terms to task titles, descriptions,
  next steps, and workstream names and descriptions, requiring all terms. A
  matching workstream includes its tasks. Dismiss Options on an outside press
  or Escape.
- Reorder and move task rows with an opaque pointer drag that reflows an
  insertion gap, auto-scrolls near edges, and never selects text; also support
  keyboard moves and Escape to cancel. Clicking a drag handle selects its row.
  Selection must not change row geometry. A move to another writable
  workstream persists through the task backend, clears a milestone that does
  not belong to the destination, and keeps the task's content, daily intent,
  and task factory.
- The canonical display order is one shared Hub-state list, used by every
  browser, view, and factory manager; it is independent of daily-plan order.
  Task backends need not store positions.
- New workstreams follow [Workstreams](workstreams.md): the user chooses the
  store explicitly, the path must be globally unused, and the detailed README
  and catalog row are written in one change guarded by the catalog revision.
- Task details are edited inline, including an optional milestone (None is
  valid), with a fixed Save / Cancel / Edit / Mark done footer. Comments are
  read from and written to the task backend.
- Show capabilities the backend does not provide (for example agent context
  usage) as unavailable rather than simulating them. Placeholder controls
  must not imply an operation they do not perform.
- Suppress pull-to-refresh while preserving ordinary touch scrolling. On
  phone-width screens the inspector opens as a full-screen panel above the
  area navigation, and the page background stays solid through the top safe
  area and browser overscroll.
- Show questions inline with suggested answers, any provided default, and a
  freeform alternative. The user must explicitly submit their answer. Waiting
  for that answer has no user-response deadline; bridge questions must not keep
  one timeout-bound MCP request open for the duration of the wait.
  Hide the ordinary message composer in both Main Pan and worker chats only
  while a question is unanswered. Immediately after submitting an answer,
  restore the normal composer with its existing draft, attachments, and height.
  Keep it editable during queued, sending, and failed answer delivery, with
  separate visible delivery status and retry controls. A failed submission
  that was not saved restores the question's answer draft and images.
  Freeform elicitation answers accept text, images, or both, with previews and
  removal and the same limits as ordinary chat: four PNG, JPEG, GIF, or WebP
  images, no more than 8 MB total. Images never select or approve a permission.
- Treat the Main Pan and worker chat composers as ordinary multiline freeform
  text fields. Give their scoped forms and textareas stable chat-specific
  names, IDs, accessible labels, `autocomplete="off"`, and text input-mode,
  capitalization, correction, and spellcheck semantics. Avoid payment,
  identity, contact, and one-time-code terminology in composer metadata and
  placeholders, and add scoped password-manager ignore metadata where
  supported. Do not disable autofill on unrelated task forms or inputs.
  Keep per-keystroke work independent of retained transcript Markdown:
  typing and incoming delivery/status updates must not reparse unchanged
  message text. Preserve the textarea's focus and selection through incoming
  activity. Enter submits, Shift+Enter inserts a newline, and Enter used to
  confirm an IME composition must not submit. Validate long-transcript typing
  and concurrent streaming in mobile browser acceptance, recording measured
  latency and any emulation or physical-device limitations.
- Preserve authored line breaks when rendering conversation Markdown. Render
  question prompts with the same Markdown renderer and link rules as messages,
  with links visibly distinguishable from surrounding text. Wrap
  long unbroken text such as paths within its message, card, or activity entry
  while ordinary prose still wraps between words; the chat pane never scrolls
  horizontally. Present streamed internal reasoning as subdued "Thinking"
  content that is visually
  distinct from the agent's response. Allow images pasted from the clipboard
  to be previewed, removed, and submitted as native ACP image content only when
  the connected agent advertises image prompt support; enforce bounded payload
  limits and surface unsupported media or capability failures.
- Open, select, and reload Main Pan and worker conversations at their newest
  content on phone and desktop. Returning to a conversation also defaults to
  the newest content; Hub does not persist incidental scroll offsets. Continue
  following incoming and streaming content only while the reader is at or near
  the bottom. Deliberately scrolling into history disables that follow behavior
  until the reader returns near the bottom or reopens the conversation.
- Keep the newest message and composer visible through delayed Markdown or
  media layout, viewport changes, phone safe areas, and software-keyboard
  resizing. Height changes must not leave a following conversation short of
  the actual bottom or disturb a reader who is browsing earlier messages.
- Keep unanswered questions visibly attached to their task and workstream.
  Dismissing a question does not answer or approve it.

Operational attention is separate from task work status. A pending question
does not change priority, work status, planned date, or task ownership.

All roles retain the configured runtime's normal shell, filesystem, skills, and
authenticated MCP capabilities. Role scope is not a tool allowlist: an
investigator or reviewer may need commands and authenticated services to gather
evidence. With Agency configured, launch through Agency's normal configuration
resolution rather than copying temporary plugins or credentials. Hub adds its
role-scoped coordination tools without inventing additional approval requirements.
This includes native helpers, task-local schedules, and background monitoring.
Monitoring must progress independently without blocking human messages; an
integration or visibility gap is not a reason to suppress a normal capability.
Capability failures describe the session that reported them, not a permanent
role restriction. After a runtime change, verify an old limitation in a fresh
specialist before proposing a delegation exception. That verification does not
authorize replaying the failed operation.

### Local worker terminal companion

Do not expose a **CLI** button in worker chat on any platform while the terminal
companion is macOS-only. The retained prototype connects to the same Hub-managed conversation,
not another native Copilot process loading its session. Hub remains the single
ACP host and owns the ordered delivery outbox, history, questions and permission
gates. Both interfaces receive live conversation/tool updates and saved history
catch-up after reconnect. Stable message IDs prevent replay after uncertain
submission; show delivery errors and require explicit retry. The first saved
answer wins; reject conflicting submissions from another view.

The initial prototype supports macOS Terminal launched only by an explicit
request through the exact local loopback browser origin. Reject unsupported
platforms, LAN/remote-browser launches and desktop failures visibly. Confirm
the companion actually connected before reporting success, coalesce repeated
requests, safely quote launch arguments, and keep connection/outbox files private
without exposing backend or ACP credentials or adding network listeners.

Closing a companion only detaches that display/input client. It never stops or
releases the worker, changes task work status, or replaces its saved session ID.
Existing Hub Stop and Resume retain their meanings. The companion is text-only:
images, rich structured forms and native Copilot slash-command parity are not
promised. Required deterministic/Playwright checks cover shared delivery,
questions, reconnect and closure; actual Terminal creation and macOS Automation
consent still require an explicit real-desktop check.

Retain all recorded conversation messages and tool activity through Hub reload
and restart; do not silently cap saved history. Refresh live state on browser
reconnect, return from the background, and network recovery, without allowing
an older snapshot to overwrite newer streamed content. Display failures inline
in the conversation and show current process/turn state for main Pan as well
as workers. Tool activity includes readable input, output, title, and status.

Opening a saved Daily Briefing is read-only: do not regenerate it, reinterpret
feedback, or replay review effects on navigation. Backend due values may carry
a local time; display their calendar date without altering the raw saved value
used by review conflict checks. Preserve the plan, review evidence, session
identities, and history. Invalid saved dates and fetch/render failures must be
visible, with a way back to Today instead of an unhandled blank application.
Repeated navigation must not grow retained history or cause backend writes.

Task and workstream mutations use one ordered optimistic queue. Apply each
change to the visible portfolio immediately, preserve undo and redo history,
and flush writes to their authoritative backend or store in order. Refresh
waits for queued writes before reading live state and replays changes made
while that read is in flight. A failed write remains visible with later intent
queued for explicit retry; do not silently roll it back or report it as saved.
The user may instead explicitly discard the blocked unsynced projection and
return to the last confirmed state.
The manual refresh control is also the queue activity indicator and spins
during both refresh reads and write flushes.

## Headless sessions

Hub acts as an ACP client to local `copilot --acp --stdio` subprocesses. Neither
ACP nor backend credentials are exposed to browser clients. Negotiate the
installed agent's capabilities rather than assuming draft protocol features.

There is one persistent main Pan conversation and one persistent conversation
per task. Active sessions use separate subprocesses. Session IDs come from the
agent's session creation response and are saved before subsequent reuse.
Supported resume/load operations reconnect the conversation; never silently
replace a failed resume with a new conversation.

When a saved session cannot be loaded, retain its identity and transcript,
surface the failure, and clear the failed worker's process request instead of
retrying indefinitely in background dispatch. An explicit Resume retries that
same identity. Missing underlying agent state requires an operator recovery
decision; the rendered transcript is not a substitute ACP conversation.

Hub launches workers only for durable backend requests. Full-Domain access is
not an instruction to request every task. Requests still follow explicit user
instructions, Pan's normal task reasoning, or applicable standing authorization.

Routine tools may run under the explicitly configured permission policy.
Questions and permission exceptions remain distinct visible interactions.
Select and verify the configured model through ACP after creating or loading
the session, before sending a prompt. A process launch flag alone may leave a
different saved model selected. If the required model cannot be confirmed,
report the failure and do not run the conversation on a substitute.
Natural-language playbook instructions guide the agent; they are not a
mechanical sandbox.

If native ACP elicitation is unavailable, a small session-bound question tool
may bridge structured questions into the same web interaction. Do not parse
ordinary prose to guess at pending questions or approvals. The bridge publishes
the pending question and ends its tool call; Hub delivers the eventual answer
in a later agent turn.

Prefer that bridge over timeout-bound native elicitation for human questions.
Persist unanswered questions and submitted answers independently of process
memory. There is no human response deadline. Accept the browser submission
after saving it, without holding its HTTP request open until the agent finishes
the delivery turn. Identify answers by question ID, reject stale submissions,
and retain failed deliveries with an explicit retry. If restart interrupts
delivery confirmation, report that uncertainty rather than silently dropping
the answer or claiming it was received. Reconnecting a waiting worker does not
send a bootstrap prompt that repeats its question.
If a preceding turn asks a question, an already-queued ordinary follow-up must
not bypass it. Keep that message visibly queued until the user answers.

Keep rapid ordinary submissions in a per-conversation ordered delivery outbox,
separate from task work state. Save text and native image payloads before
acknowledging acceptance; preserve them through delivery errors, reconnects,
and restarts. The browser retains unconfirmed submissions and stable message
IDs, and retries those IDs rather than creating duplicate messages or history.
Deliver follow-ups after the entire answer/preceding turn finishes, not merely
after its first output. A failed head blocks later delivery, never editing.
Distinguish queued/not delivered, sending/awaiting receipt, delivered/processing,
and delivered/waiting for user input. Receiving a prompt does not complete its
turn, release its successors, or imply queue health. Only an ACP prompt response
settles that request; neither elapsed time nor final-looking prose is completion
evidence. Retain completed, failed, and interrupted outcomes in message history.
Render each stable message ID's text and images once, in its original bubble.
Show the truthful receipt **Delivered** in the bubble's top-right header/status
area, alongside its timestamp and using the existing **Turn completed** visual
treatment without implying completion. Do not repeat the message in a delivery
panel above the composer. Queued, sending, failed and interrupted states,
visible errors, and retry/continue controls stay attached to the same bubble;
browser-only unconfirmed submissions remain visible until reconciled with saved
history by ID. Apply the same presentation to main and worker chats, text and
images, desktop and phone, through reload/reconnect. Announce concise status
changes accessibly without re-announcing the full content, and allow the header
to wrap cleanly without crowding the timestamp or overflowing the viewport.
A post-receipt turn failure remains an explicit blocked head, not a successful
delivery-and-completion fallback. Offer continuation of queued successors
without replaying the received prompt. A preceding-turn failure must also be
visible and require explicit recovery rather than silently draining follow-ups.
Recheck queued work after a drain finishes so answer/turn settlement cannot lose
a wake-up. Questions and permissions always retain their gates.

Show explicit retry for unconfirmed deliveries. Reconnect to the same ACP
session and reconcile accepted prompts against its saved history before
resending an interrupted or failed delivery with uncertain receipt, including
when its previous process is still connected. Never interrupt another active
turn or pending question merely to perform that check. A confirmed receipt
without settlement is an interrupted/unknown turn outcome, never a completed
turn and never permission to replay the prompt. Correlate receipt and prompt
start/stop/error evidence with stable message and turn IDs. Surface unresolved
settlement and recovery errors; do not automatically declare success on a timer.
Retain image previews in history;
never substitute inaccessible filesystem references for native image content.
Native elicitation that cannot carry a freeform/image answer is cancelled and
continued in a saved image-capable prompt to the same agent; permission
outcomes retain their existing semantics.

## Main Pan and Domain instructions

Load the chief role, the relevant `system/` contracts, the configured Domain's
`pan.md`, and the machine playbook catalog. Retain the existing Markdown
separation between judgment and mechanics: Pan chooses task edits and requests;
Hub applies task operations and observes requests.

Pan reads and manages the complete eligible portfolio for planning, briefing,
and task execution. Backend ownership rules still exclude tasks belonging to
other people.

Give Pan backend-neutral tools for live task enumeration, individual tasks and
comments, project destinations, workstream context, and task mutations. Read
live task state before every mutation and verify writes. When Domain
instructions require a named project
for creation, obtain and pass an explicit project ID. Do not create in Inbox
as a success-shaped fallback.

Task creation opened from a workstream card preselects that exact workstream
path and its optional `default-playbook` metadata. General task creation leaves
the workstream unselected rather than silently choosing the first catalog
entry. Backend project destination and workstream are distinct: when one
non-Inbox project name exactly matches the selected workstream title, Hub may
preselect it, but the destination remains explicit and editable before
creation. Ambiguous or unmatched destinations require user selection.

Main Pan also receives the normal local operational tool surface, explicit
Hub session inspection, stop, and message operations, and the daily-plan and
factory tools described in [Daily plans and factories](#daily-plans-and-factories). It may diagnose logs,
processes, builds, and saved conversations and perform bounded Hub recovery.
This operational authority does not make main Pan the implementer of a worker's
assigned task.

The main session does not implement development tasks itself. It records the
outcome, task guidance, workstream, and selected playbook, then requests a
worker with `agentStatus=requested`. It does not invent a session ID.

Existing references to a worker terminal mean that worker's Hub chat. Main
Pan lists tasks needing attention and directs the user to those conversations;
it does not collect answers on behalf of another session.

Before the first worker session, task chat shows an explicit launch action
instead of message input. A stopped task with a saved session shows its
conversation history and an explicit resume action instead of message input.
Message input is available while the worker process is active, and sending
during an active turn queues the follow-up behind that turn. A structured
question remains a distinct interaction and keeps ordinary message submission
disabled until answered.

Resume only reconnects the saved conversation. In particular, resuming a Done
or rejected task without a new operator message must leave the worker running
and ready for discussion; the worker must not replay its prior
completion updates or recreate `worker-release.json`. The explicit resume
action itself is not completion of a new request.

An explicit user request for more work in that conversation can continue,
correct, extend, or redirect the assigned task. The worker re-reads live state,
reopens the task through `pan-task reopen`, verifies it is open, and records the
revised request and next step before continuing in the same saved conversation.
No new task or separate reopening approval is required merely because the prior
request was completed. The follow-up can revise task scope; separate publication,
access, and other approval requirements still apply. Ordinary discussion alone
leaves the completed status unchanged. Hub does not infer a work-status change
from arbitrary messages or reconnects.

## Persistent chief schedules

Hub may persist explicitly configured schedules for messages to the same chief
conversation or requests through the existing structured Daily Briefing flow.
Expose schedule enumeration, creation, editing, pause/resume, and deletion to
the chief, and a Schedule tab in the chief conversation. Workers do not receive
this portfolio scheduling authority.
That boundary does not prohibit task-local timers or PR/build monitoring.

A schedule specifies exactly one future one-off date/time or recurring cron
expression and an explicit timezone. Interpret offset-free one-off times in
that timezone; recurring runs follow its local clock. Verify the saved schedule
and returned next run before claiming registration. Scheduling never bypasses
Domain permissions, task approvals, or review of briefing proposals.

Schedules survive Hub restarts. After downtime or sleep, dispatch a missed
schedule once using the actual current time, then advance recurring schedules
from now rather than replaying every missed occurrence. Hub cannot wake a
sleeping or powered-off machine. Pending chief questions or saved answers
defer scheduled work; an active briefing request also defers another scheduled
briefing. Message runs queue behind an active turn without bypassing questions.

Persist the running attempt and advance its next run before dispatch. Record
confirmed dispatch or failure and expose waiting reasons and errors in Log
and the Schedule tab. A restart during an unconfirmed run records it as failed
rather than silently replaying potentially delivered instructions. Editing,
pausing, or deleting a schedule does not cancel work already dispatched.

## Daily plans and factories

### Daily plans

A daily plan is a date-qualified, ordered arrangement of canonical tasks into
four groups: **Must do**, **Goals for the day**, **If time**, and **Other**. Plan order
and grouping are independent of canonical task order, priority, and
next-action dates; placing a task in a plan never edits the task. Each entry
records whether the user or Pan set it. Hub prunes plans older than its
retention window. Pan may read and change plans through `get_daily_plan` and
`set_daily_plan_task`, applying Domain policy and briefing agreements as it
would for any other planning change.

Overview also includes today's ungrouped tasks in Other: open tasks due today
or overdue, plus tasks completed today. This read-only fallback does not seed
or rewrite plan data. Dragging into any of the four groups persists an explicit
assignment. Removing an explicit entry does not hide a task still in today's
scope; it returns to Other. Triage always supplies an explicit group for every
task remaining in today's scope, defaulting to Other when no stronger
commitment is agreed, while preserving the user's choices and order.
Moving into or within Other captures its fallback tasks as explicit entries
in the visible order so placements relative to them survive reloads.

### Factories

A factory is an explicit, user-created assignment of execution to exactly one
canonical **task** or **workstream**:

- A **task factory** delivers that single task. It has no backlog of its own.
  Its topmost agent is the task's **crew chief**; there is no factory manager.
- A **workstream factory** owns ongoing execution of that workstream's
  canonical backlog with a crew limit of one to four. It has its own
  **factory manager**: a dedicated, persistent agent session distinct from the
  Pan chief, scoped to that factory. Each task has one crew chief.
- A task factory takes precedence over its workstream's factory. A task never
  has competing executors, and at most one factory exists per assignment.

Hub has no backlog autopilot. Deciding which backlog task is ready is a
business decision made in Markdown: the manager follows Hub's factory-manager
boundary, reviewed Domain instructions, and playbooks, and requests a crew
only for a task that is ready for agent execution now. It never staffs a
personal chore, an appointment, or work waiting on the user, another person,
or any external input; a passed due date alone is not readiness. Requesting a
crew never waives approvals that the Domain or playbook require.

Starting a workstream factory is the user's explicit grant of bounded triage,
prioritization, canonical ordering, and staffing authority over its own open
backlog only. Managers can update priority and current next step, and reorder
owned tasks without moving unrelated task slots in the shared order. They do
not create tasks, move them across workstreams, or do portfolio triage or task
implementation. Re-read live scope before writes and verify the result. The interface states the grant
before starting. Hub enforces the mechanics on every manager request: the
task must belong to the factory, be open and not delivered by its own task
factory, the factory must be running, and active plus already requested crews
must stay within the crew limit. Ordinary launch guards, playbook
concurrency, and backend ownership still apply. The manager receives a short
event note when the factory starts or resumes, an owned crew finishes, or the
crew limit changes; its factory context lists each owned task's assigned and
resolved playbook and any launch block. Hub startup alone never wakes it or requests work. The manager
conversation persists across restarts and accepts user messages like any
agent.

In chat mode only, a crew chief can request, inspect, message, and stop
**implementor**, **investigator**, and **reviewer** assignments as needed.
These are Hub-owned ACP conversations, not native Copilot subagents. Each
inherits its original crew's task, factory, reviewed playbook, and workspace
guidance and is independently selectable in the agent map for conversation,
structured questions, and activity. Specialists do not delegate or own task
status, canonical comments, delivery, or release. A specialist submits an
explicit result to its crew chief's conversation, then stops; a turn ending
does not complete either the assignment or canonical task. The crew chief
incorporates the result and remains accountable for validation, approvals,
durable task state, and release.

Keep assignment outcomes, runtime activity, and message delivery independent.
A submitted specialist result completes the work it covers; queued or failed
follow-ups do not revoke that outcome or prove additional instructions were
handled. Retain pending instructions and expose failed delivery separately as
**Message needs review**, with navigation to the saved conversation and its
receipt/retry controls. Never silently acknowledge, replay, or discard them.
Starting a later authorized assignment does not erase the earlier handoff.
An idle chief remains idle even when a specialist has a blocker; show current
work blockers on the affected assignment and factory, not as the chief's own
activity. Genuine questions and work blockers retain their attention signals.

The reviewed Domain's `pan.md` owns model choices in exactly one
`## Agent models` section containing a JSON code block. It maps all six role
IDs (`pan`, `factory-manager`, `crew-chief`, `implementor`, `investigator`,
`reviewer`) to exact runtime model IDs. Hub must not offer model controls,
persist model overrides, or supply fallback selections. Missing or invalid
choices prevent launch. Domain choices apply at next launch or reconnect;
connected agents keep the model confirmed by ACP. Do not prompt if ACP cannot
confirm the exact selection. Native terminal crews receive the Domain's crew
chief model on launch; their terminal workflow is unchanged and Hub-managed
specialists are chat-only.

Factory work status is an owner-authored report, separate from execution
lifecycle and agent activity. Persist one atomic `report` per factory with
`status` (`working`, `blocked`, `waiting`, or `idle`), short plain-English
`text`, and server-assigned `updatedAt`. Only the active workstream manager or
the chief leading a task factory may call `report_factory_status`; workstream
crews, specialists, and portfolio Pan cannot overwrite it. Reporting never
pauses a factory, changes tasks, or starts work.

The lead reports after assessing live work, on meaningful changes, and before
ending a turn or asking for a decision. A fully blocked backlog needs `blocked`
and its reason. Mixed progress remains `working` with a summary such as
"Working on 2 tasks, 1 is blocked". Use `waiting` for normal external progress
and `idle` for no remaining work. Cards and factory details show this report,
not the last command, tool output, or an inferred task-count summary. A task
factory shows Done when its task's authoritative work Status is `done`,
overriding any stale report; open and rejected tasks keep the reported state,
workstream factories never show Done, and Running/Paused lifecycle stays
separate. Before a first report, show an explicit unreported state. Keep
operational warnings and questions separate, and keep interactive controls
stationary as reports change.

Task completion, agent turns, and factory lifecycle are independent. A worker
releasing itself, a turn ending, or a task closing does not close its factory.

- **Pause** takes effect before any other step: Hub refuses new launches for
  the factory's tasks immediately, waits for an in-flight dispatch pass, then
  stops the active workers and the manager, retaining their saved sessions and
  Agent-independent task state, and records which tasks it stopped. A worker
  that remains active is reported as a failed pause, never as paused and
  idle; pausing again retries. While paused, Hub refuses to launch, message,
  or answer any task the factory owns, and dispatch skips its restorable and
  requested tasks, so nothing silently restarts a worker. Pan may pause a factory with
  `pause_factory` and enumerate them with `list_factories`.
  Stopping or breaking a crew chief stops its specialist processes. A specialist
  retains its assignment and history but never starts on Hub restart or factory
  resume alone; resume it explicitly in its original active crew after recovery.
- **Resume** relaunches the tasks Pause stopped from their saved sessions,
  skipping tasks that are no longer open or are already active, then
  reconnects a workstream factory's saved manager conversation and sends it a
  resume note. Tasks or a manager that fail to reconnect stay recorded for
  retry and are reported; the interface offers the retry.
- **Close** removes the factory. It requires a paused factory, except a task
  factory whose task is no longer open, and is refused while any owned worker
  or the manager is still active. Resume and Close remain user actions.
- If the worker of a new task factory cannot launch or its request is
  refused, remove the factory and surface the failure instead of leaving an
  empty factory.
- A worker already running or requested without an owning factory — at
  startup or through the ordinary request flow — is adopted into a new task
  factory so the factory floor reflects every active executor.

Record factory creation, pause, resume, close, adoption, requests, and plan
changes in Log.

## Playbooks and dispatch

Use the existing [playbook](playbooks.md) loader and assignment semantics.
Workers use one reviewed Domain source: local `domainPath` or a pinned remote
`domainRepo` and `domainRevision`. Do not silently substitute the remote default
branch. The same source supplies Domain instructions and playbooks.

Snapshot the selected task and its comments, Domain instructions, selected
playbook, full workstream catalog, and selected workstream with source
provenance when opening a worker process. A named playbook selects its configured
working directory; a playbook without one starts in the task's private Hub
session directory so its Markdown can select or clone the correct workspace.
Task workspace setup and delivery decisions remain in Markdown. A blank
assignment uses the configured general default. An unavailable named assignment
remains requested and is not launched until Pan repairs it. Invalid
configuration is not a fallback case.

The mechanical dispatcher polls the selected backend for explicit requests
across the complete eligible portfolio. Hub-originated request writes may
trigger an immediate poll. A task already managed by Hub is not launched twice.
Work status, priority, dates, dependencies, and inferred readiness do not
filter requests. Backend ownership policy still determines eligibility.
Paused factories block requests for the tasks they own. Factory managers add
requests only through the bounded policy in [Factories](#factories).

An optional positive `concurrency` value in a playbook limits that playbook's
simultaneously managed workers on the Hub host. Hub restores previously running
managed sessions first after restart and counts them against the limit. It then
launches requested tasks in stable backend precedence order until capacity is
full. Deferred tasks remain requested without changing work status, dates,
saved session IDs, or any other task field.

Persist the ACP session ID and observed running status before beginning worker
execution. Keep task completion and worker closure independent. Requests are
durable backend state, not an in-memory queue. Log failed launches and leave
the request visible for retry instead of clearing it as if work had started.

Adding request polling does not add recurring autonomous chief scans. Those
need separate authorization.

## Completion and interruption

Retain the existing `worker-release.json` convention for the first release.
The worker persists and verifies its final task outcome, then creates the
empty release file as its final action. Hub refuses release while an unfinished
specialist remains live, and waits for specialist processes to stop before
closing the crew. Specialist completion does not create that file or modify
the task's outcome or Agent status.

A resumed Done or rejected task remains active while waiting for the operator's
first new message. The fact that its saved conversation and work status record
an earlier completion is not a fresh release request.

## Local deployment

The machine's Hub deployment path serializes canonical builds, browser
acceptance, and service deployment with one host-wide lock shared by every
worktree. A deployment of the integration branch must:

1. refuse an overlapping operation and a dirty, detached, wrong-branch, or
   diverged canonical checkout;
2. fetch the configured remote branch, build its exact commit in an isolated
   staging checkout, and record that commit as the browser and server build
   identity before changing the canonical checkout;
3. fast-forward the canonical checkout only, stop the configured service for
   artifact promotion, atomically replace the built browser and server
   directories, and restart that exact service;
4. verify health and served asset identity through loopback and the configured
   Tailscale origin; and
5. restore and restart the prior built artifacts when promotion, restart, or
   verification fails, while surfacing the failure.

Deployment never changes task work status or treats restart as worker
completion. Installed clients regularly check for a waiting service-worker
version. They present an update-ready action rather than forcing a reload that
could destroy unsent composer text or interrupt active interaction.

This deployment gate applies when a task delivers a new commit to the
configured Pan Hub integration branch. A task that does not change that branch
must still merge, update, and verify every canonical checkout or production
surface it did change, but must not restart Hub merely as a generic completion
ritual. The worker remains live, and therefore retains its playbook concurrency
slot, through every applicable merge, deployment, and production verification
gate.

When a process actually exits, clear its agent status while retaining its
session ID and work status. An ordinary ACP end-of-turn is not a process exit
or release request. Waiting for input does not release the worker.

Stopping or restarting Hub must not present interrupted interactions as
successful. A graceful service restart preserves running worker intent and
restores those saved conversations before consuming new capacity; it does not
clear Agent status or change work status. Connection-bound questions must be
reissued if their original connection is lost. A browser disconnect does not
stop workers.

## Debugging and tests

Write a local debugging log with timestamps and enough session/task context to
follow launches, requests, connection failures, and process exits. Do not log
credentials. Expose the log location in operational documentation.

Automated coverage should focus on core backend and session behavior, scope
checks, question responses, and persistence. Do not create a brittle visual
regression suite while the product is iterating. Relevant Hub UI, browser API,
task mutation, and workstream-loading changes must additionally pass the
rendered browser acceptance suite before being reported complete.

The acceptance environment is a second, explicitly marked local Hub instance.
It must use a configurable non-production port and a dedicated root containing
all generated configuration, Domain fixtures, task data, Hub state, logs,
process identity, and browser profile. Its deterministic local task backend
must preserve the same create, read, update, status, comment, project,
workstream, and date contracts used by Hub. Resettable fixtures cover writable
and non-writable workstreams, recurring and non-recurring dates, comments,
session states, and rejected writes.

Acceptance startup must fail closed rather than inherit normal configuration:
reject the production port, remote Domains, trusted origins, wildcard scope,
production task backends, or any configuration, credential-bearing home,
state, session, Domain, fixture, or agent path outside the acceptance root.
Use a deliberately failing fake agent executable; browser portfolio acceptance
does not launch a real agent. Stop only the process whose live acceptance
identity matches the generated process record.

Browser automation drives the built application through user-visible controls
and verifies authoritative fixture persistence after reload. At minimum it
covers task selection and inline editing with persisted comments, keyboard
and pointer moves between workstreams and daily-plan groups, browser history
and deep-link reload that restores unsaved edits, drafts, search, and scroll,
visible mutation errors with retry or discard, failed messages keeping their
draft, shared task order, workstream creation, factory creation failure,
workstream factory pause/resume/close with a dedicated manager session,
refusal of work for paused factories, and the phone layout. A failed run must preserve actionable diagnostics,
including a screenshot and trace, and must never fall back to mocked handlers
or a production service.

Exercise the built application in a real browser: talk to Pan, have it create a
task in the configured Domain and request the selected worker, answer that
worker's question, and inspect the saved outcome and conversation. Start with
harmless local file changes; the first real task should be a bounded change with
an explicitly agreed delivery boundary.

## Cutover

Do not run the terminal runner and Hub against the same task requests
simultaneously. Verify the Hub before switching launchers. Preserve launcher
backups, existing conversations, and any unrelated running sessions.

Full-Domain access must remain visible after cutover. A working Hub is not
implicit approval to request or launch the backlog.
