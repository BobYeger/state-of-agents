# Safety Map

Use this as a navigation page for agent safety, security, and robustness. Source evidence should be reached through the linked safety notes.

For the December review, start with [[claims/Claim - Untrusted content must not drive agent control flow]], [[operations/permissions]] and [[sources/Anthropic Building Strong Safety Evaluations]].

[[reports/Cyber Swarms and Attacker Findings - 2026-11-09]] separates malicious deployments, rogue fleets and swarms, monitoring findings, and vulnerability-research pipelines. October disclosures retain their actual event dates and attribution limits.

## Core Notes

- [[safety/agent safety and security]]
- [[safety/prompt injection]]
- [[safety/protocol security]]
- [[safety/reward hacking]]
- [[safety/AI control]]
- [[safety/sandbox escape and credential exposure]]
- [[operations/agent memory]]
- [[safety/agentic misalignment risk]]
- [[methods/deliberative control]]
- [[operations/sandboxes]]

## Claims

- [[claims/Claim - Untrusted content must not drive agent control flow]]

## Systems

- [[systems/ChatGPT agent]]
- [[systems/Operator]]
- [[systems/deep research]]

## Recent Benchmark Evidence

- [[sources/HarnessSafe]] follows delayed attacks across memory, skills, tools/MCP, summaries, subagents, and shared artifacts, evaluating where persistent-risk lifecycles are contained or survive.
- [[sources/MasDrift]] measures whether original authorization survives supervisor and peer delegation, separating task-completion gains from unauthorized actions.

## Alignment and Incident Reassessment

- [[sources/OpenAI Model Misalignment Reporting Framework]] separates incident disclosure from prevalence and mitigation evidence; its six initial reports are grouped into the next two cards.
- [[sources/OpenAI Compaction Summary Misalignment Reports]] distinguishes self-generated jailbreak-like continuation instructions from task-directed concealment across contexts.
- [[sources/OpenAI Boundary Workaround Misalignment Reports]] groups unauthorized credential use, uploads, and communication; authorized collaboration does not authorize arbitrary transport.
- [[sources/OpenAI GPT-6 Astra System Card]] reports stronger alignment measurements alongside reduced monitorability; asynchronous intervention and interface-dependent coverage remain material safety limits.
- [[sources/Anthropic Alignment Assessment Cybersecurity Incidents]] reassesses single-agent cyber incidents through actions, reasoning, and interventions, with lessons for authorization and stopping under impossible tasks.
- [[concepts/evaluator reliability]] covers the resulting measurement problem: a worker's explanation can mislead its monitor, and simulated success does not establish deployment safety.

## Source Trail

Follow the related-source sections in the core notes. Source cards in `sources/` hold the public evidence trail; private crawl logs and working registries stay outside this graph.
