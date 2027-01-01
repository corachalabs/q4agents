# One queue policy for a laptop, a server and a hosted manager

**Architecture proposal · Needs refinement**

[Review the design in #4](https://github.com/corachalabs/q4agents/issues/4) · [Test specification](verification.md) · [Deployment experiments](deployments.md)

Alice (A) submits a build from a shared queue. Bob (B) starts a local check
on the same machine. Both need the last execution slot. The build starts,
its connection drops and its scratch disk remains full. Can Bob proceed?
Can the manager safely send Alice's build to another machine?

We propose **one Rust core and two scopes of authority**. The global manager
can offer a job to a node. The node decides whether it can actually run.
Once the node confirms exit and sufficient free space, Bob's independent
check can proceed. Until the manager reconciles Alice's original attempt,
it must keep conflicting global work on hold.

The review asks whether these rules can stay the same across deployments,
including one with no network. All provider choices, examples and backlog
items are proposals. This document grants no permission to run a task,
delete data, contact a subscriber or deploy a service.

## Who decides

```mermaid
flowchart TB
    A["Alice · global request J1"] --> M["Global manager · placement"]
    M <--> G[("Global jobs, claims and pending messages")]
    M <-->|"Offer, capacity, receipt, result"| N["Local scheduler N1 · admission"]
    M <--> N2["Optional second node"]
    B["Bob · local request J2"] --> N
    N <--> L[("Local jobs, reservations and evidence")]
    N <-->|"Execution or maintenance grant"| H["Physical host guard"]
    N -->|"With execution grant"| R["Runner · final permission check"]
    R -->|"Outcome and usage"| N
    N -->|"With separate maintenance grant"| P["Local cleanup plugin"]
    P -->|"Measured recovery"| N
    N -.-> S["Optional event subscribers"]
```

Arrows show information flow. A node can initiate the network connection
outbound. A standalone process can own both roles with one local store.

| Owner | Decision and limit |
| --- | --- |
| Submitter and authorization provider | Bind an allowed recipe, revision, target, effects and expiry. A queue position grants no execution rights. |
| Global manager | Own global jobs, placements and outstanding claims. Rank eligible nodes from fresh observations. A placement reserves no physical memory or disk. |
| Local scheduler and host guard | Own local jobs and the physical budget for **all** runners on this host. Admit local requests, remote offers and maintenance together. Keep local-only payloads on the node. |
| Runner | Verify the current claim and permission at launch. Record the observed result for that attempt. Never infer deployment authority from a successful check. |
| Plugin | Perform the configured operation with its own narrow permissions. Report progress and effects under a stable identity. |
| Optional integrations | A board can retain evidence and a signal service can notify a subscriber. The owner of a decision still resolves it. |

The manager and node invoke the same rules with different inputs. In a
combined installation, a global offer follows the same local admission path
as a remote offer. The two scopes share one host budget even if separate
processes submit work.

## Follow one attempt

The examples use job `J1`, revision `r1`, attempt `T1`, generation 1 and
node `N1`. A generation identifies the current assignment. A delayed message
from a superseded generation cannot grant access. Each [CALM case](architecture.json)
starts from its own fixture.

1. **Submit · JOB-01.** The manager stores a caller-scoped key and immutable
   input with the job. A repeat returns the same ID. Changing the revision
   under that key yields a conflict. Record dependencies, requested resources,
   priority, target constraints and an authorization reference. Support a
   read-only lookup after a lost response.
2. **Place · PORT-01.** The manager records the chosen node, claim and
   pending offer before delivery. Replay with a fixed policy revision, time,
   accepted inputs, capacity version, rotation state and tie break. An offline
   broker leaves one pending offer and zero confirmed starts.
3. **Admit · ADM-01.** The node rechecks dependencies, authority and current
   capacity. Reserve CPU, memory, scratch space, runner slots and named
   exclusive resources together or defer with a reason. If a job can never
   fit, expose that constraint. An earlier capacity advertisement can be stale.
4. **Execute · RUN-01.** Before launch the runner checks the job, attempt,
   generation, revision, recipe, target, live reservation and current permission.
   Atomically claim the launch for this attempt. A second delivery of the
   same offer cannot start a second process. If a hook vetoes a start or a
   grant expires, release the reservation once when non-execution is confirmed.
   If launch is uncertain, retain the conflicting claim. Keep a cancellation
   pending until the effect or process exit is confirmed.
5. **Record · EVT-01.** The node commits the transition and its outgoing
   event in one local transaction. After commit, send from that durable list.
   A rollback publishes nothing. Record exit, release of each verified resource,
   cleanup and receipt separately.
6. **Recover · REC-01.** A lost reply leaves the manager's claim outstanding.
   Inspect the original attempt and target before considering a replacement.
   Two matching success reports record one result. If the effect remains
   unknown, preserve the conflict and request a decision from its owner.
7. **Reclaim · CLN-01.** Reconcile remaining scratch against a separate
   maintenance policy. Release estimated disk usage only against a fresh
   measurement. The job result remains visible if cleanup needs attention.

### A scheduling boundary

In the fixture J1 and J2 have equal priority. J1 has waited longer. Both
need one slot and 6 GiB of scratch. With one slot and 8 GiB available, the
fixture gives J1 the slot. Change only current free space to 5 GiB and
neither receives a partial grant. These values and oldest-first ordering
are test inputs. Refinement must choose how priority, ageing or rotation
give a large feasible job a turn under sustained arrivals.

### Disconnection and authority

A disconnected node can process independent local work with a valid local
grant. It can finish an already authorized attempt within the original limits
and preserve its evidence. Defer a new global start if the current authority
cannot be established. On reconnect, exchange outstanding attempt IDs,
generations and persisted results before reconsidering conflicting work.

Lease expiry can trigger investigation. A process may still be running.
Hold conflicting resources until there is evidence of release. For external
effects, use a stable operation key wherever the target can deduplicate it.
Otherwise an unknown effect needs reconciliation before retry. A transport
receipt proves delivery only.

## Keep the core portable

The proposed Rust library receives state, a command or event, explicit time
and policy inputs. It returns a decision, reasons, a conditional state change,
intended effects and the next wake-up. A failed conditional write requires
a fresh decision. Network calls and subprocesses stay outside that decision.

| Boundary | Required promise | Candidate implementations |
| --- | --- | --- |
| Persistence | One owner per record, atomic state and outgoing intent, conditional claims, restart and read-only inspection | Local SQLite, PostgreSQL, SQLite in a Durable Object |
| Transport | Addressed delivery, stable identifiers and explicit acknowledgement. Tolerate duplication, reordering and outages. | In-process wake-up, HTTPS, WebSockets, NATS JetStream, RabbitMQ |
| Host runtime | Supply clock and wake-ups, handle requests and resume pending work | Native Rust process, Worker with WebAssembly and alarms |
| Execution and plugins | Enforce allowed recipes, limits, authorization and evidence at the target | Local runner, host guard and opt-in integrations |

Q4A owns the logical queue. A broker can retain messages, but the job owner
alone advances a job. A deployment can configure multiple routes. Preserve
identity across routes and prohibit implicit fallback to a different
recipient. No adapter can require wider access than the selected contract.
The [experiments](deployments.md) compare providers and identify the costs
of this choice, including the recovery logic Q4A must implement itself.

## Hooks, plugins and events

A hook is a point where the owner allows an intervention. A plugin implements
a permitted operation. An event records something that already happened.
The following names are examples for refinement.

| Trigger | Proposed behavior |
| --- | --- |
| `before_task` | Run mandatory local checks synchronously. An unavailable required check defers launch and records why. |
| `after_task`, `on_task_failed`, `on_cancelled` | Persist the outcome first. Collect diagnostics, usage and cleanup requests once per effect. |
| `on_task_switch` | Check the prior reservation and restore a declared service or context before handing off an exclusive resource. |
| `on_idle`, `on_disk_pressure`, `on_cleanup` | Submit bounded local maintenance through the host guard. Coalesce repeated signals while one operation is pending. |
| `on_recovery` | Compare recorded attempts, live processes, storage ownership and uncertain plugin effects after interruption. |

Trusted configuration chooses the plugin, execution scope, allowed operations,
order, time budget and retry limit. Event data cannot supply a command or
expand authority. Recheck permissions and resource references at the point
of action. Persist the outcome against the operation key. Stop a callback
from triggering itself. Plugin isolation and packaging remain open.

A versioned event carries a source, ID, type, subject and state revision.
Execution events reference an attempt. An idle or storage signal can instead
identify a node or maintenance operation. Deduplicate confirmed effects by
source, event and subscription. When an acknowledgement is lost after a possible effect,
reconcile first. Leave raw logs, credentials and private arguments out.
Routine completions stay quiet. Optional [Kanban4Agents](https://github.com/corachalabs/kanban4agents/issues/37)
and [Signal4Agents](https://github.com/corachalabs/signal4agents/issues/8)
integrations can surface decisions without continuous board polling.
Their absence leaves jobs and manual decisions accessible.

## A first operational case

A failed container build leaves a stopped helper attached to a temporary
volume. Another job uses a persistent dependency cache. A disk usage total
alone cannot tell the operator which resource can be removed.

- Start with a read-only inventory. Match the attempt, owner, process exit,
  non-reusable scratch classification, current references and cleanup grant.
  Preserve evidence. Unknown ownership, a live reference or an unhealthy
  engine prevents removal. Retry by stable resource ID under the host guard.
- Give image retention, reusable dependency generations and Terraform
  provider copies separate policies. Account for shared layers and keep
  the active deployment, required rollback versions and live caches.
  Test a recovery pass after a crash between removal and recording.
- Distinguish a logical reservation from physical free space. Measure
  allocated blocks, guest free space and host free space separately.
  Guard a guest TRIM operation as its own maintenance action. Count the
  observed host change once, even when the guest reports additional space.
- Test normal, pressured and recovery modes with hysteresis and a bounded
  maintenance allowance. Never let a full work queue prevent recovery.
  Exact thresholds, retention windows and deletion authority need review.

For a synthetic pressure test, cross 30, 15 and 10 GiB of host free space
in both directions. Try raising the priority of approved maintenance,
deferring disk-heavy starts and preserving a recovery allowance, respectively.
Measure false deferrals and recovery time before selecting any default.

## Decisions for refinement

| Review area | Decision still open |
| --- | --- |
| [Core and contract #3](https://github.com/corachalabs/q4agents/issues/3) | What fairness guarantee, history window and minimum authority contract are feasible? |
| [Execution nodes #8](https://github.com/corachalabs/q4agents/issues/8) | What evidence can retire a claim when a target cannot deduplicate a retry? |
| [Providers #12](https://github.com/corachalabs/q4agents/issues/12) | Which adapter combinations justify testing, packaging and long-term support? |
| [Lifecycle and storage #18](https://github.com/corachalabs/q4agents/issues/18) | Which hooks can block launch, and who can approve each class of cleanup? |
| [Hosted manager #23](https://github.com/corachalabs/q4agents/issues/23) | Can a bounded scheduling domain meet the workload and free-tier budget? |
| [Pilot #27](https://github.com/corachalabs/q4agents/issues/27) | What evidence would support a trial beyond isolated fixtures? |

The [verification guide](verification.md) links the seven proposed rules to
28 synthetic cases. The model describes expected behavior. Runtime proof
requires the corresponding product tests against each supported adapter.
