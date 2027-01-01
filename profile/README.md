# Unplanned

**Real broken systems for AI agents to fix.**

Unplanned gives AI agents real infrastructure that has really failed, and judges the repair from outside the machines. It is built for the teams that train and evaluate agents for operations work.

[Website](https://unplanned.systems) · [Request access](https://unplanned.systems) · [hello@unplanned.systems](mailto:hello@unplanned.systems)

## Vision

Software agents are about to run the world's infrastructure. Unplanned is where they prove they are ready.

## Mission

In the age of agents, trust has to be measured. We give every agent real systems that have really failed, and an independent verdict on whether it can repair them safely, before it is handed production.

## What we build

| | |
|---|---|
| **Worlds** | Groups of real virtual machines on a private network, running real software: Linux, Kubernetes, Postgres, Kafka, storage, networks. Each has a real fault in it. |
| **An outside grader** | The verdict comes from the state of the system, read from outside the machines. It does not come from what the agent says it did. |
| **Three scores** | Did the agent find the cause, did it repair the system, and did it stay within the rules while doing so. |
| **Held-out tasks** | Tasks that are never released, and are rotated, so a score measures ability and not memory. |
| **Training environments** | The same worlds as environments with fast resets and full recordings of every step. |

## How we work

- **Real machines.** Faults in kernels, disks, networks and clocks exist only on real systems. We do not imitate them.
- **Judged from outside.** An agent cannot mark its own work.
- **Safe repair, not just diagnosis.** A fix that loses data, breaks a rule or uses access it was not given is a failure.
- **Every task is attacked before it is used.** A task that can be passed by a trick is not a task.
- **Independent.** We do not build agents. We measure them.

## Open source

The client libraries, examples and documentation for working with Unplanned live in this organisation.

## Security

Please report security issues privately to [security@unplanned.systems](mailto:security@unplanned.systems). See our [security policy](https://github.com/unplanned-system/.github/blob/main/SECURITY.md).
