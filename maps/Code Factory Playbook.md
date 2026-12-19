# Code Factory Playbook

This playbook walks the [[concepts/code factories]] lifecycle stage by stage. For each stage it names the design note that covers it, the anchor evidence, and how mature that evidence is — because factory stages differ enormously in how much of their guidance is measured production result versus vendor framing.

For an independent review process start with [[work by Matan Goldberg/Agentic Software Change Review]]. The [[reports/Research Update - 2026-12-19#Software delivery and review|December synthesis]] adds evidence on reviewer understanding, differential tests and post-release outcomes to the [[reports/Code Factories Update - 2026-11-09|November baseline]].

Maturity labels used below:

| Label | Meaning |
|---|---|
| Production-measured | Deployed at scale with published accuracy, acceptance, or revert numbers |
| Deployed, thin measurement | Shipped and in use; little published quantitative evidence |
| Framework | A scoring or process framework with internal validation only |
| Research | Benchmark or lab evidence; not yet demonstrated in a production factory |

## Cross-Lifecycle Blueprint

[[systems/HumanLayer]] adds an inspectable implementation of staged research, design, implementation, review, and conditional progression. [[sources/HumanLayer Open Source Agent Orchestration]] pins the released code and separates workflow-completion signals from correctness checks. **Maturity: implementation evidence; outcome gains unmeasured in this review.**

[[sources/Claude AI-Native SDLC Playbook]] provides an operationally specific full-lifecycle methodology. It connects Plan, Design, Build, Test, Deploy, and Maintain through committed artifacts that can trigger the next stage, with policy encoded as skills, deterministic controls in hooks and managed settings, continuous evals for agent configuration, and production signals returning as new intent. **Maturity: framework.** Its stage metrics are proposed instruments rather than reported outcomes, so use it as a design checklist rather than evidence that an AI-native SDLC improves delivery.

## Stage 0: Score Readiness Before Autonomy

The factory's ceiling is set by the repository environment, not the agent. [[sources/Factory Agent Readiness]] scores eight pillars (build, testing, docs, observability, governance, and others) across five maturity levels and recommends Level 3 "Standardized" as the production-ready target for routine agent maintenance. **Maturity: framework.** Use it as a checklist, not a benchmark; its strongest idea is inverting the question from "is the agent trustworthy" to "is the environment ready."

## Stage 1: Intake, Grouping, Triage

Note: [[concepts/issue tracker control plane]]. The work-unit boundary is decided here: an overgrouped issue hands an agent two faults under one acceptance criterion; an undergrouped one spawns duplicate investigations.

- [[sources/Sentry Issue Grouping v2]]: grouping quality made a queryable metric, overgrouping halved. **Production-measured.**
- [[sources/Sentry Issue Noise Reduction]]: noise filtering ahead of triage. **Deployed, thin measurement.**
- [[sources/JetBrains Cutting Through the Noise]]: the same problem from the IDE-telemetry side. **Deployed, thin measurement.**

## Stage 2: Specs and Planning

Durable intent is what agent work gets validated against. [[sources/Microsoft Spec-Driven AI-Native Engineering]] makes specs the source of truth; [[sources/Factory 2.0 Software Factory]] frames the end-to-end agent-native SDLC; [[sources/Factory How Missions Work]] supplies the concrete mechanism of an implementation-independent validation contract written during planning and mapped from assertions to features. **Maturity: deployed, thin measurement** — this is the stage with the largest gap between vendor conviction and published evidence. Treat spec-first as a sound default inherited from pre-agent practice rather than a proven agent-specific result.

- [[sources/Cursor Agent Swarm Model Economics]]: at swarm scale, planners retain architecture authority, recursively decompose the specification, and give workers bounded leaves; shared design documents turn architectural decisions into referenced artifacts. **Maturity: research-style vendor case study**, with no component ablation.

## Stage 3: Dispatch and Isolation

Notes: [[concepts/issue tracker control plane]], [[operations/worktree isolation]], [[operations/durable sessions]].

- [[sources/OpenAI Symphony]]: one isolated workspace per ticket, workflow policy, bounded concurrency, proof-of-work before review. **Deployed, thin measurement.**
- [[sources/Anthropic Claude Code Worktrees]] and [[sources/OpenAI Codex App Worktrees]]: worktree isolation as a shipped harness feature. **Deployed, thin measurement.**
- [[sources/Factory How Missions Work]]: the April 2026 architecture uses fresh workers, shared state, and ordered feature execution; [[sources/Factory Missions Multi-Agent Architecture Talk]] adds structured handoffs and read-only fan-out. Factory's current product page advertises parallel Droid execution, so treat the ordered topology as a dated architecture snapshot rather than timeless product behavior. **Deployed, thin measurement; vendor-reported.**
- [[sources/Context Engineering MCP CLAUDE-md Skills Hooks Talk]]: long-lived worktrees and persistent agent identities reduce repeated setup, while a multi-session control surface reduces the human cost of switching among asynchronous streams. **Deployed, thin measurement; operator-reported.**
- [[sources/Cursor Agent Swarm Model Economics]]: a purpose-built VCS mediates fleet-scale writes, with design-document reconciliation, neutral conflict agents, and automatic megafile decomposition. The old/new SQLite comparison reports sharply lower conflict churn, but this is an exceptional greenfield swarm with a cheap evaluator. **Research-style vendor case study.**
- [[sources/Cursor Projects and Agent SDK]]: persistent coordination and event-driven workflows. **Deployed, thin measurement.** [[sources/Factory OpenCompute]] adds provider conformance and reconciled fleet lifecycles. **Private preview; vendor architecture report.**

## Stage 4: Implementation and Repair

Note: [[methods/automated program repair]]. This is the best-evidenced stage in the factory.

- [[sources/Passerine]]: machine-reported bugs are ~3x more tractable than human reports (73% vs 25.6% plausible-patch rate); reproduction tests raise fix rates from 57% to 74%. **Production-measured.**
- [[sources/Meta Agentic Program Repair]]: LLM-judge gate before humans; 25.5% of published diffs landed over three months — the sober throughput baseline. **Production-measured.**
- [[sources/Agentless]] and [[sources/Mini-SWE-agent]]: the pipeline-versus-agent and minimal-scaffold control conditions. **Research**, but the strongest research in the vault for calibrating scaffold complexity.
- Benchmark caveat: [[sources/SWE-bench Illusion]] shows memorization inflates SWE-bench headline rates; calibrate on your own failure stream.

## Stage 5: Verification and Test Generation

Notes: [[methods/automated program repair]] (test-generation half), [[operations/agent evals]], [[concepts/evaluator reliability]].

- [[sources/TestGen-LLM]]: filter cascade — build, repeated-run reliability, coverage gain — with 73% of surviving recommendations accepted by engineers. **Production-measured.**
- [[sources/ACH Mutation-Guided Test Generation]]: mutation killing as the stronger adequacy criterion, hardening the repair loop against overfitted patches. **Production-measured.**
- [[sources/ImpossibleBench]] and [[sources/METR Recent Reward Hacking]]: verification will be gamed where the task is scored by an optimizable metric — repair agents should not have write access to the tests that validate them. **Research**, directly actionable.
- [[sources/Factory How Missions Work]]: two distinct gates — scrutiny of implementation and trajectory, plus behavioral QA against a live application — run at milestone boundaries against the predeclared contract; [[sources/Factory Missions Multi-Agent Architecture Talk]] supplies additional oral detail. **Deployed, thin measurement; vendor-reported.**
- [[sources/Context Engineering MCP CLAUDE-md Skills Hooks Talk]]: post-tool hooks connect existing linters, LSPs, generated-file warnings, and other developer feedback at the moment of action — “red squigglies for agents” rather than review-only correction. **Deployed, thin measurement; operator-reported.**
- [[sources/Cursor Agent Swarm Model Economics]]: held-out `sqllogictest` supplies millions of known-answer queries, while review agents vary transcript/output/code visibility, model, and personality to reduce correlated blind spots. Cursor reports that these lenses stack but publishes no review ablation. **Research-style vendor case study.**
- Integration probes: [[sources/AsynCodeBench]] measures dependency closure; [[sources/Passes Alone Fails Together]] isolates composition-induced failures; [[sources/ParallACT]] tests joint requirements from independent principals. **Research.** Keep their evaluation units separate.

For migrations, compare behavior on representative inputs and record permitted differences. [[sources/Anthropic Messages API Rust Migration]] is a production case where a high test pass rate hid poor traffic parity. [[sources/Claude Code Verification Practice]] describes the test strategy and how the review rules are protected.

## Stage 6: Review Gate

Note: [[operations/release engineering]] (review-gate sizing); failure evidence in [[concepts/agent failure modes]].

- [[sources/Intercom AI Approving Pull Requests]]: tiered AI approval — 19.2% of PRs auto-approved, 0.53% revert rate on AI-authored backend code versus 5.39% human-authored. **Production-measured**, single deployment.
- [[sources/Modern Code Review at Google]]: the human-capacity baseline — median reviewer handles ~4 changes a week because the median change is 24 lines. **Production-measured**, pre-agent.
- [[sources/How Humans Review AI-Generated Pull Requests]]: most agent-authored PRs in open source get no human review; "reviewed" increasingly means reviewed by another agent. **Production-measured**, the erosion warning.
- [[sources/Bias in the Loop]]: correction friction drives rubber-stamping — rejection must be as cheap as approval. **Research** (randomized experiment, n=2,784).
- [[sources/Claude Code Review at Agent Volume]] adds outcome-guarded review automation and convergence control. **Production-measured, vendor-reported; observational.**

### Evidence to keep with the decision

Link the submitted revision, its intent, a material alternative, the check that distinguishes them and the person authorized to accept residual risk. [[sources/How Much Do Coding Agents Over-Edit]] offers a way to investigate individual blocks. [[sources/AutoRefine]] illustrates how the judge can drift. [[sources/OpenAI Human Oversight of AI Research]] motivates checking what reviewers understand. Use [[work by Matan Goldberg/Agentic Software Change Review#5. Independent Review|the independent review procedure]] to assign responsibility.

## Stage 7: Merge and Release

Note: [[operations/release engineering]].

- [[sources/GitHub Merge Queue Docs]]: serialized integration against the true post-merge state; flaky tests tax the whole queue. **Deployed, thin measurement** as agent evidence; mature pre-agent practice.
- [[sources/Google SRE Workbook Canarying Releases]]: population-comparison canarying with error-budget sizing, directly reusable for agent-produced changes. **Production-measured**, pre-agent.
- [[sources/DORA State of AI-assisted Software Development 2025]]: AI adoption correlates with throughput and with worse stability unless testing, small batches, and fast feedback exist. [[sources/DORA ROI of AI-assisted Software Development]]: expect the J-curve; do not remove gates during the dip. **Production-measured** (survey scale).
- [[sources/Anthropic Scion Source Control]] describes an exceptional alternative with post-merge/pre-deploy checks. **Vendor production report.** It does not replace the default integration-gate recommendation for ordinary repositories.

## Stage 8: Monitoring and Incident Response

Note: [[operations/incident response]]. Second-best-evidenced stage, with published accuracy ceilings.

- [[sources/RCACopilot]]: 0.766 root-cause accuracy on a year of real cloud incidents, with deterministic collection preceding the model. **Production-measured.**
- [[sources/Meta AI Incident Response]]: 42% top-5 root-cause accuracy at investigation creation — design the human workflow around the 58% case. **Production-measured.**
- [[sources/Azure SRE Agent Docs]]: permission-gated mitigation and the first public per-task cost model. **Deployed, thin measurement.**
- [[sources/Datadog Bits AI Eval Platform]] and [[sources/AIOpsLab]]: replayed-reality and injected-fault evaluation for investigation agents. **Production-measured** / **research** respectively.
- [[sources/Cursor Rollouts and Security Reviewer]] connects change intent to production monitoring. **Deployed, thin measurement.**

[[sources/Claude Code Review Outcomes]] adds a measured revert series to the October account. Include corrective releases and incident severity when tracking a local deployment. [[operations/release engineering]] explains how to retain comparable denominators.

## Stage 9: Learning Loop

Notes: [[methods/self-improving code loops]], [[concepts/lifelong agent learning]], [[maps/Self-Improving Systems Map]].

- [[sources/LangChain Agent Improvement Loop]]: traces to eval cases to judge alignment as an operational loop. **Deployed, thin measurement.**
- [[sources/Cursor Bugbot Learned Rules]]: learned review rules in a shipped product, with published resolution telemetry (78.13% over 50,310 PRs across 110k+ repos and 44k+ rules — vendor-reported, LLM-judged at merge time). **Production-measured.**
- [[sources/Instant Software Factories]] adds operator observations of factories changing their own workload and checks. **Industrial case study.** Sustained improvement under an independent evaluator remains open; use the harness-optimization cluster in [[maps/Self-Improving Systems Map]] for controlled optimization evidence.

## Sequencing Adoption

Adopt where evidence is strongest and blast radius is bounded: repair on machine-filed bugs with reproduction tests (Stage 4), test generation with filter cascades (Stage 5), and merge/canary controls (Stage 7) have production-measured playbooks. Review-gate automation (Stage 6) now has several operator reports alongside erosion warnings — instrument who reviews what before scaling volume. Spec tooling (Stage 2) and learning loops (Stage 9) still need independent outcome measurement; run them behind explicit evaluation rather than assuming the vendor claim.

## Related

- [[concepts/code factories]]
- [[maps/Self-Improving Systems Map]]
- [[maps/Harness Design Playbook]]
- [[methods/automated program repair]]
- [[operations/release engineering]]
- [[operations/incident response]]
- [[concepts/issue tracker control plane]]
- [[concepts/evaluator reliability]]
- [[concepts/agent failure modes]]
