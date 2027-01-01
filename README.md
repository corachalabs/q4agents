# Q4Agents

Q4Agents is a proposed Rust queue manager for people, AI assistants and automation.
The project is in design. There is no executable or installation procedure yet.

Q4Agents, including the original design materials in this repository, is
licensed under the [GNU Affero General Public License, version 3 only](LICENSE)
(`AGPL-3.0-only`). Third-party materials retain their own licenses.

[Report a problem or suggest a change](CONTRIBUTING.md). Pull requests are
currently limited to repository collaborators. We do not promise a response
or review time.

## Disclaimer

**You are responsible for the actions you authorize AI agents and other
automated systems to take on your behalf.** If you implement this design,
check each task's command, target and permissions before execution.
An agent could submit a destructive command that fits the resource budget.
Admission to the queue alone does not authorize execution.

Before using an implementation in production or other critical environments,
assess its suitability, isolate runners, limit their permissions, verify
results and keep recoverable backups of the data they can change.

We provide these design materials as is, without warranty of any kind, to the
extent permitted by applicable law. See sections 15–17 of the
[GNU AGPL v3](LICENSE) for the full disclaimer of warranty and limitation
of liability.

## Design

A manager would admit tasks according to priority, time spent waiting and
available CPU, memory and concurrency. Runners would execute the admitted
tasks and report their results. The first design targets a single runner
while keeping the manager independent of the execution host.

The first scheduling question is how to let short tasks start quickly without
leaving larger tasks waiting indefinitely. Candidate approaches include
rotation between task classes and early estimates of resource availability.

The [queue architecture proposal](docs/proposals/queue/README.md) explores
how one Rust core could support local and distributed execution. The
[design review](https://github.com/corachalabs/q4agents/issues/4) is open
for refinement.

## Links

- [Project site](https://labs.coracha.dev/q4agents/)
- [Coracha Labs](https://labs.coracha.dev/)
