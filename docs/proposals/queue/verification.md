# Check the proposed queue design

If Alice (A) loses the result of a global job, can Bob (B) still use the
same machine? Compare `REC-01/lost` and `REC-01/offline`. The manager keeps
the global claim while the outcome is uncertain. In the offline case the
node has confirmed local exit, can reserve capacity again and has separate
permission for Bob's independent job.

## Read the fixtures

The [CALM model](architecture.json) has two flows, seven controls and 28 cases. Each
case starts from its own synthetic state. A case ID combines a control
with the key under `requirements[0].config.cases`. Each `then` lists the
observations an eventual product test should check. Unspecified fields
remain open for refinement.

| Control and owner | Boundary to test |
| --- | --- |
| JOB-01 · manager | Resubmit a key with a changed revision and check that the original job survives. |
| ADM-01 · node | Give two equal-priority jobs one slot. Reduce free scratch from 8 to 5 GiB before reserving 6 GiB and check that neither job holds a partial grant. |
| RUN-01 · runner | Deliver the same attempt twice and count one physical start. Vary permission, revision and generation separately and observe each grant. |
| REC-01 · manager | Drop the result, let the reply timeout pass and check the claim before replaying the original result twice. |
| EVT-01 · node | Roll back an exit record. In a separate run, deliver one committed event through two transports to the same subscriber and count effects. |
| CLN-01 · cleanup | Deny maintenance admission, fail the engine health check or add a live reference in separate trials. Each must preserve the scratch. |
| PORT-01 · manager | Replay one placement decision on native and Wasm targets. Disconnect the broker and inspect the pending assignment. |

Compare `RUN-01/expired`, `RUN-01/changed` and `RUN-01/superseded` with
`RUN-01/unknown`. When the runner proves that execution never started,
the node releases the host grant once. When a launch receipt is missing,
the node holds the grant pending reconciliation. For a confirmed launch,
count starts before process exit. Cleanup after confirmed exit requires
a separate host admission and explicit authority over the target.

The oldest-first tie break and resource amounts are fixture inputs. The
manager observes global claims. The node records local starts and presents
that evidence after reconnection.

## Check the declarations

Run from this directory with Node.js 24 and npm. The first run may download
the pinned FINOS CALM CLI. The [pattern](pattern.json) binds the participants,
relationships and control owners. The [requirement](queue.requirement.json)
checks the case format, distinguishing inputs and expected observations.

```sh
npm exec --ignore-scripts --yes --package=@finos/calm-cli@1.76.1 -- \
  calm validate --strict -p pattern.json -a architecture.json -f pretty
```

Expect zero errors and warnings. For a negative check, use `jq` to change
one observation in a disposable copy.

```sh
check_dir=$(mktemp -d) || exit 1
cp pattern.json queue.requirement.json "$check_dir/" || exit 1
jq '.controls["CLN-01"].requirements[0].config.cases.shared.then.removed = 1' \
  architecture.json > "$check_dir/architecture.json" || exit 1
(
  cd "$check_dir" || exit 1
  npm exec --ignore-scripts --yes --package=@finos/calm-cli@1.76.1 -- \
    calm validate --strict -p pattern.json -a architecture.json -f pretty
)
```

Expect a validation failure at
`/controls/CLN-01/requirements/0/config/cases/shared/then/removed`.
A missing dependency or file leaves the check inconclusive. The model
checks declared outcomes. Verifying actual scheduling, crash recovery and
resource reclamation requires running product tests against each adapter.
