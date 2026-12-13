<p align="center">
  <img src="https://raw.githubusercontent.com/twinswarm-ai/.github/main/profile/twinswarm.png" width="112" height="112" alt="TwinSwarm logo">
</p>
<h1 align="center">TwinSwarm</h1>

**How can a team of AI agents tell when the work is really done?**

We build multi-agent systems and benchmarks for tasks that take many steps to complete. Our starting point is simple: an agent's report of success should be a claim we can check.

## What we build

**TwinSwarm** coordinates agents through a shared record of the task. Agents can work in parallel, share findings, and pick up where another agent left off. With **Twin Verification**, a separate agent checks the proposed result against the original goal.

**SwarmGym** gives agents isolated environments where they can act and we can measure the outcome. For example, if an agent says it restored a service, the benchmark checks whether the service works again. A record of the steps helps us understand how the agent got there.

## Research questions

- When does a team of agents outperform a single agent with the same time and compute budget?
- Which mistakes can an independent verifier catch, and which do both agents miss?
- Can feedback from verifiable outcomes help agents recover from mistakes on longer tasks?

## Research updates

We'll share public benchmarks, technical notes, and publications here as they become available.
