# Which queue deployment fits the workload?

A developer wants to start offline on a laptop. Later, the team wants a
second machine to help. Eventually both hosts may sleep through the weekend.
Can the global job survive all three arrangements with the same scheduling
rules? These experiments support the [architecture review](README.md).
They describe proposed tests and estimates only.

## Deployment choices

| Profile | Where decisions run | Proposed storage and delivery | Failure to rehearse |
| --- | --- | --- | --- |
| Standalone | One native process owns the manager and local scheduler roles. | SQLite and in-process wake-ups. | Terminate between commit and wake-up. Recover pending work on restart. |
| Self-hosted | A native manager runs on a dedicated server or alongside a worker. Other machines run local schedulers. | SQLite for one owner or a PostgreSQL experiment. Outbound HTTPS and WebSockets, with optional broker routes. | Lose the combined manager and worker. Keep independently authorized local work available elsewhere. |
| Serverless | A Worker routes requests to a Durable Object for each scheduling domain. Each execution host runs the native local scheduler. | Durable Object SQLite, alarms and hibernating WebSockets. The baseline uses no Cloudflare Queues. | Disconnect all runners for 72 hours. Reconnect, reconcile and recheck authority before starting anything. |

A machine may run as a standalone installation, manager only, worker only,
or manager and worker. Keep manager storage independent of disposable runner
volumes. A single manager remains a point of unavailability for new global
decisions. Hosted coordination can accept jobs while all execution nodes are
offline. Work waits for a capable node. Replication, failover and migration
of a live manager require separate designs.

### How to move between profiles

Export durable IDs, policy revisions, pending decisions, claims, results and
undelivered events. Quiesce writes and reconcile or explicitly preserve
in-flight attempts. Verify a restore before switching the writable owner.
Simulate a failed cutover and show how to restore a single writer without
releasing an unknown claim. A transport switch can replay messages against
the same job IDs without changing the owner.

## Compare transports on the same fixtures

Start with direct, authenticated HTTPS and WebSocket connections. A node
reports capabilities and a capacity version, then requests work or responds
to a wake-up. On reconnect, use its durable position to recover missed
offers. Scope credentials to a node and its allowed targets. Bind an offer
to an immutable job, attempt and generation. Recheck the target's local
allowlist before execution.

| Experiment | Advantage to evaluate | Counterexample to test |
| --- | --- | --- |
| In-process | A laptop needs no daemon or network. | Lose every in-memory notification after commit and recover from SQLite. |
| Direct HTTPS and WebSockets | Nodes can initiate connections through a firewall. | Deliver an offer just before a disconnect. Resume over HTTPS without a second launch. |
| [NATS JetStream](https://docs.nats.io/learn/topologies/leaf-nodes) | Test connected sites with separate local domains and outbound leaf connections. | Cut the link and reconnect. Verify which subjects crossed it and that local-only work stayed local. Define any copying explicitly. |
| [RabbitMQ](https://www.rabbitmq.com/docs/federated-queues) | Test a standalone broker and federated queues where teams already operate them. | Vary prefetch and disconnect a consumer. Check [redelivery](https://www.rabbitmq.com/docs/reliability) and ensure routing preserves execution scope. |

Run each adapter alone, then deliver the same event on two authorized routes
to one subscriber. Compare wait times, outstanding offers, duplicate effects,
recovery time, memory, CPU, disk and operator steps. Reject adapters that
acknowledge execution on receipt, lose committed work after a restart or
require broader permissions. Keep native provider priorities advisory.
The core makes the final scheduling decision from recorded inputs.

## Can the hosted manager stay within a free tier?

Compile the same scheduling library for native and [Rust on Workers](https://developers.cloudflare.com/workers/languages/rust/).
Keep platform entry points and I/O in their adapters. Start with one
scheduling domain and one durable owner for its claims. Cross-domain
atomic reservation remains out of scope for this experiment.

1. Accept a bounded request and authorize access to the named domain.
   Store the job and pending notification together in a
   [SQLite-backed Durable Object](https://developers.cloudflare.com/durable-objects/api/sqlite-storage-api/).
   Keep large outputs on the execution side and retain only evidence references.
2. Keep deadlines in an indexed table. Set the object's [single alarm](https://developers.cloudflare.com/durable-objects/api/alarms/)
   for the earliest pending wake-up. Process a bounded batch, recheck current
   state and schedule the next alarm. Test repeated delivery, a crash while
   rearming and recovery after retries are exhausted. Reconcile overdue work
   on activation and provide an explicit recovery path.
3. Accept outbound node connections using [WebSocket hibernation](https://developers.cloudflare.com/durable-objects/best-practices/websockets/).
   Restore state from storage after waking. Treat notifications as hints.
   Verify missed work against the original authority on reconnect.
4. Keep each job until an explicit retention decision. [Cloudflare Queues](https://developers.cloudflare.com/queues/platform/pricing/)
   has a 24-hour message lifetime on Free. The weekend test must pass with
   this service disabled. Running a separate broker in [Cloudflare Containers](https://developers.cloudflare.com/containers/platform/pricing/)
   would also introduce a paid dependency.

### Illustrative capacity test

Use two nodes, 500 daily jobs, eight HTTP calls per job and 1,000 status
queries. One poll per minute per node adds 2,880 calls, yielding **7,880 HTTP
requests per day** before retries. Poll every second and polling alone costs
172,800 calls. Compare both with hibernating connections under the same burst.
Measure connection upgrades, inbound messages, alarms and storage operations
under their own metering rules.

| Published Free allowance checked on 2027-01-01 | What to measure |
| --- | --- |
| [Workers](https://developers.cloudflare.com/workers/platform/limits/) · 100,000 requests per day and 10 ms CPU per HTTP request | Account headroom and CPU during peak admission batches, including authentication. |
| [Durable Objects](https://developers.cloudflare.com/durable-objects/platform/pricing/) · 100,000 requests and 13,000 GB-s per day | Active duration, messages, reconnects and wake-ups. |
| [Durable Object SQLite](https://developers.cloudflare.com/durable-objects/platform/pricing/) · 5 million rows read and 100,000 rows written per day, 5 GB total | Indexed scans, index writes, evidence retention and restart recovery. |
| [Observability](https://developers.cloudflare.com/observability/pricing/) · 0.5 GB daily ingestion across covered account datasets | Logs and traces alongside other workloads. Check the effect of losing new telemetry. |

Recheck prices and existing account usage before any pilot. A request estimate
alone cannot establish zero cost. Simulate exhausted limits and a failed
commit. Return a clear failure or an uncertain submission that can be looked
up with the same key. Keep local work within its own grant. Require a separate
decision before buying capacity or changing providers.

## Evidence for a decision

Use disposable nodes, synthetic data and a fixed clock. Repeat the
[28 cases](verification.md) with the same inputs in each applicable profile.
Vary only the adapter, outage timing or declared boundary under test.
Capture a manifest with the tested revision, policy version, route, actor,
input observations and expected versus actual effects. Report untested
combinations explicitly. Include a teardown and a replay after restart.

Start with a capacity wait and a lost reply. Then add one failed container
build with an orphaned volume and one protected cache. Finally compare
optional board and signal integrations absent, enabled and interrupted.
No experiment requires production credentials, a live deployment or an
external notification.
