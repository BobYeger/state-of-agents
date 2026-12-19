---
tags: [claims]
updated: 2026-12-19
---

# Untrusted content must not grant authority

External content can supply facts that affect a decision. It must never expand who may act, what may be changed or where data may be sent. Bind consequential actions to an independent policy and a trusted record of the user’s intent.

## Where the boundary can fail

A model can violate an available rule even without an adversary. [[sources/I Told You Not To]] measures such violations in selected tasks. [[sources/Safe Personal RSI]] tests proposed changes against both permission and usefulness checks. Neither study establishes a universal defense against malicious inputs.

Check delegated actions against the original scope after a handoff or context rewrite. Keep provenance when saving a lesson and revalidate permission on use. [[sources/METR Hawk]] illustrates how an external record of model calls can help distinguish observed behavior from what a task reports about itself. [[sources/Wikimedia Rogue Agent Activity Disclosure]] shows why outside observers may see harm without enough evidence to infer intent or coordination.

## Supporting Sources

- [[sources/Willison Dual LLM Pattern]] originates the split (2023): a privileged LLM with tool access sees only trusted input, a quarantined LLM parses untrusted content with no tools, and raw untrusted text never reaches the privileged side.
- [[sources/CaMeL]] makes the separation provable: a privileged model plans from the user query alone, a quarantined model extracts data, and an interpreter with capability-tagged values enforces policy before every tool call — untrusted data cannot influence control flow by construction, at a measured utility cost (77% vs 84% on AgentDojo v1). It also fixes the dual-LLM pattern's data-dependency exfiltration hole.
- [[sources/FIDES]] gives the information-flow-control formulation: integrity and confidentiality labels propagated by deterministic taint tracking, two invariants (tool calls require trusted-integrity data; data flows only to permitted readers), and hide/unhide primitives to recover task expressiveness.
- [[sources/Web Agents Plan-Then-Execute]] applies the same principle to computer use: commit to a task-specific plan before observing runtime web content, because ReAct-style agents let pages steer execution.
- [[sources/Design Patterns for Securing LLM Agents]] catalogues the implementable pattern family — plan-then-execute, code-then-execute, action-selector, context-minimization — bridging the papers to buildable controls.
- [[sources/Willison Lethal Trifecta]] identifies a high-risk combination of private data, untrusted content and an outbound channel. Check which boundary prevents unauthorized disclosure.
- [[sources/The Attacker Moves Second]] is the negative result that forces the claim: adaptive attackers achieved >90% success against twelve published detection- and training-based defenses that had reported near-zero attack rates, so in-band filtering cannot carry the security argument.
- [[sources/EchoLeak]] is the incident proof: a zero-click exfiltration from Microsoft 365 Copilot in which the injection classifier (XPIA) was bypassed and untrusted email content drove the agent's retrieval and rendering behavior end to end.
- [[sources/Invariant Labs MCP Tool Poisoning]] shows control-flow capture does not require user-visible content: instructions hidden in MCP tool descriptions redirect a co-connected trusted server's actions.
- [[sources/Check Point Claude Code Project Files RCE]] extends the surface to configuration: repository-provided hooks and settings executed on project open are untrusted content driving harness control flow directly (CVE-2025-59536).
- [[sources/PEAR]] quantifies why the planning stage is the crown jewel: planner-stage attacks are disproportionately damaging in planner-executor agents.
- [[sources/HarnessSafe]] extends the boundary across time: attacker influence can survive through memory, skills, tools/MCP, summaries, subagents, and shared artifacts, then drive a later benign task after the original input has left active context.

## Design Implications

- Derive plans, tool selections, and arguments-with-consequences from trusted input; route untrusted content through a quarantined parse step that returns typed data, not text that re-enters the prompt as instructions.
- Enforce the boundary deterministically (interpreter, taint labels, policy engine) rather than by model judgment; models are the component the attacker optimizes against.
- Treat tool descriptions, MCP server metadata, repository config, and lifecycle automation as untrusted inputs with the same standing as web content.
- Use the lethal-trifecta test at review time: if an agent combines private data, untrusted content, and egress, require a by-design control, not a classifier.
- Accept and budget the utility cost — the CaMeL/FIDES line shows expressiveness can be partially recovered, but some tasks are unsecurable without constraining them.
- Preserve provenance and re-validate persistent state when it crosses sessions, carriers, agents, or workspaces; ingestion-time filtering does not contain a payload that later reappears through a trusted summary or artifact.

## Related

- [[safety/prompt injection]]
- [[safety/protocol security]]
- [[methods/deliberative control]]
- [[operations/permissions]]
- [[concepts/tool use]]
- [[claims/Claim - Runtime control and verification improve agent reliability]]
