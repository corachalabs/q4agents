# Q4Agents

Q4Agents is a proposed Rust queue manager for people, AI assistants and automation.
The project is in design. There is no executable or installation procedure yet.

## Design

A manager would admit tasks according to priority, time spent waiting and
available CPU, memory and concurrency. Runners would execute the admitted
tasks and report their results. The first design targets a single runner
while keeping the manager independent of the execution host.

The first scheduling question is how to let short tasks start quickly without
leaving larger tasks waiting indefinitely. Candidate approaches include
rotation between task classes and early estimates of resource availability.

## Links

- [Project site](https://labs.coracha.dev/q4agents/)
- [Coracha Labs](https://labs.coracha.dev/)
