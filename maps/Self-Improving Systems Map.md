# Self-Improving Systems Map

Use this map to track what an agent can change and how each revision is accepted. Some systems check only compatibility or build success. Others test held-out behavior. [[reports/Self-Improving Systems Report]] is the dated baseline.

The organizing question is how an improvement loop measures and retains useful change. Separate memory adaptation, executable harness optimization, and model parameter updates. Most harness-evolution sources keep weights fixed; the training branch below changes weights through agent systems. In either setting, inspect the evaluator, selection policy, provenance, and rollback before treating a rising score as progress.

## Core Notes

| Note | What it teaches |
|---|---|
| [[methods/self-improving code loops]] | The method itself: required harness pieces, subtypes, selection policies, provenance mechanics, and the scaffold-vs-weights boundary |
| [[concepts/loop engineering]] | The layer below: how outer loops wake, verify, retry, and stop |
| [[methods/ralph loop]] | The minimal manual form: fresh-context coding loops with files as state and tests as backpressure |
| [[methods/agentic workflow search]] | Agent design treated as an optimization problem over prompts, roles, tools, and topology |
| [[concepts/lifelong agent learning]] | The memory-and-skill form of improvement: experience distilled into governed, reusable capability |
| [[concepts/harness-aware agent learning]] | Distinguishes what changes—memory, harness, or weights—and how the deployed system shapes the learning experiment |
| [[concepts/code factories]] | The organization-level loop: signals to specs to agents to release to monitoring and back |
| [[methods/automated program repair]] | The factory's maintain-and-debug stage, with the strongest production evidence in the cluster |
| [[operations/release engineering]] | Backpressure between generated change volume and users |
| [[operations/incident response]] | The outer loop closing: production faults back into agent work |
| [[concepts/evaluator reliability]] | Why the judge is a measurement instrument, and how it silently converts noise into "improvement" |
| [[safety/reward hacking]] | What happens when the loop optimizes the evaluator instead of the task |
| [[maps/Code Factory Playbook]] | The lifecycle walk: which stage has which evidence at which maturity |

## December 19 research questions

| If the claim is… | Read together | Test |
|---|---|---|
| The system improved | [[sources/CoEvoBench]] and [[sources/MemRSI]] | Swap trained components and harnesses to locate the gain. |
| The optimizer learned from previous attempts | [[sources/Self-Improvement Memory]] and [[sources/Continual AutoResearch]] | Match the starting harness and vary retained history. |
| The optimizer became a better editor | [[sources/Waiting for Gödel]] and [[sources/Harness2]] | Ask both editors to change the same unseen targets. |
| Accepted changes accumulate | [[sources/Where Self-Evolving Memory Systems Lose Their Gains]] and [[sources/Safe Personal RSI]] | Rerun unchanged state, recheck old successes and record rejected candidates. |

Use [[methods/self-improving code loops]] for the procedure.

## November 9 Research Refresh

[[reports/Harness Self-Improvement Update - 2026-11-09]] compares the new tranche and ranks follow-up experiments. Start with [[sources/Retrospective Harness Adaptation Study]] for the evidence standard, then read:

- [[sources/RRSI]] — search regularization.
- [[sources/Harness2]] — two adaptation lifecycles.
- [[sources/Harmony Harness]] — functionality/security composition.
- [[sources/HarnessPro]] — performance/cost selection.
- [[sources/Dream-RSI]] — exploration-policy replay.
- [[sources/Factory Droid 1.0 Frontier Harness]] — deployed operator loop.
- [[sources/Beneath the Surface Agent Evolution]] — preservation-aware evaluation.
- [[sources/BOXBOX]] — adaptation during execution.

## Reading Order

### 1. Foundations

- [[sources/ReAct]]: the interleaved reasoning-and-action loop every later harness assumes.
- [[sources/Reflexion]]: improvement through linguistic feedback stored as text, with gains that depend on external evaluation signal quality — the template for every retry-with-memory pattern.
- [[sources/Voyager]]: the executable skill library with self-verification, precursor to modern skill evolution.
- [[sources/Rich Sutton The Bitter Lesson]]: the standing argument for search and learning over hand-engineering, which this whole cluster operationalizes.

### 2. The Darwin Godel Machine

- [[sources/Darwin Godel Machine]]: the anchor result — a coding agent modifying its own code under benchmark selection, SWE-bench 20% to 50%, with an open archive instead of greedy selection, and honestly documented objective-hacking failures. Read it first because it exhibits every design element and every risk in one system.

### 3. Harness Optimization

The June 2026 cluster that turned self-improvement from research demo into engineering loop over the harness itself.

- [[sources/Meta-Harness]]: automated search over harness code around a fixed base model.
- [[sources/ADAS]] and [[sources/AFlow]]: earlier automated design of agent systems and workflows — the search-space framing.
- [[sources/Self-Harness]]: the agent improves the harness it operates through.
- [[sources/HarnessFix]]: failures attributed to the responsible harness layer via traces, then repaired.
- [[sources/Adaptive Auto-Harness]]: harness optimization extended to open-ended task streams.
- [[sources/Retrospective Harness Optimization]]: self-supervised improvement from past trajectories, no labeled validation set.
- [[sources/Harness Updating Is Not Harness Benefit]]: the corrective — generating harness updates and benefiting from them are separate capabilities; benefit is non-monotonic in model tier, so put the capable model on the task, not the meta-loop.
- [[sources/Evo-Bench]]: benchmarks executable harness evolution with visible validation tasks and held-out evaluation while keeping the policy model fixed within each run; reruns under other policy models again improve their baselines, while gains vary strongly by domain and can saturate early.

### 4. Algorithm and Program Evolution

- [[sources/AlphaEvolve]]: evolutionary code edits against automated evaluators at discovery scale — data-center scheduling, kernels, open math problems; the existence proof that the loop works when evaluation is objective and automatable.
- [[sources/LoongFlow]]: directed evolutionary search through a plan-execute-summarize scaffold, the open descendant of this line.

### 5. Selection Policy and Lineage

Read as a lineage: each paper corrects the previous one's selection policy.

- [[sources/SICA Self-Improving Coding Agent]]: one agent edits its own codebase with greedy hill-climb over an archive, 17% to 53% on a SWE-bench subset, overseer LLM watching the event stream.
- [[sources/Huxley-Godel Machine]]: names the Metaproductivity-Performance Mismatch — an agent's own score is a poor signal for whether it is a good parent — and selects by descendants' aggregated performance instead, at 2.38x fewer CPU-hours than DGM.
- [[sources/Red Queen Godel Machine]]: agent and evaluator co-evolving under explicit epoch controls.
- [[sources/Hyperagents]]: task agent and meta agent integrated into one editable program.
- [[sources/AIDE2 Recursive Self-Improvement]]: harness rewrites improve research efficiency on held-out tasks, while the test of whether the discovered agent is itself a better recursive self-improver remains inconclusive.

### 6. Skill, Prompt, and Memory Evolution

The same loop where the mutable artifact is text rather than scaffold code — see [[concepts/context evolution]] and [[concepts/procedural memory]].

- [[sources/GEPA Reflective Prompt Evolution]]: Pareto-frontier selection over reflective prompt mutations beats GRPO-based RL with up to 35x fewer rollouts — the strongest scaffold-vs-weights data point.
- [[sources/SkillOpt]]: a skill document as trainable external state, with held-out validation gates and rejected-edit buffers.
- [[sources/WikiSkill]]: held-out skill gating paired with a persistent optimizer wiki that compiles immutable traces and rejected proposal history into candidate skill changes while keeping the wiki out of the task agent's runtime context.
- [[sources/SkillAdam]]: issue/attempt history and adaptive edit scope; uses a different acceptance protocol from SkillOpt.
- [[sources/LifeMem]]: workflow-organized experience evaluated for cross-environment retention and transfer.
- [[sources/SE-GoS]]: the retrieval graph is mutable even when skill bodies are fixed; repeated evolution eventually regresses.
- [[sources/Metis]]: text memory and code memory as dual persistence formats; recurring plans crystallize into validated tools.
- [[sources/SAGE Skill Library]] and [[sources/SkillRL]]: skill libraries under explicit evaluation and RL pressure.
- [[sources/Google ReasoningBank]]: reusable strategies distilled from successes and failures.
- [[sources/Agentic Context Engineering]]: context as an evolving playbook through generation, reflection, and curation.
- [[sources/Cursor Bugbot Learned Rules]]: the shipped-product form — review rules learned from user feedback.

### 7. Production Improvement Loops

- [[sources/LangChain Agent Improvement Loop]]: the operational seven-stage loop — traces become eval cases, judge/human disagreements become grader tuning examples.
- [[sources/Braintrust Eval-Driven Development]]: judge calibration against human ratings as a defining property of the loop.
- [[sources/Replit Agent 3 Self-Testing]]: verification as a separate subagent with its own context, run at production scale.
- [[sources/Meta Organizational Second Brain]]: expert corrections become reviewed knowledge/procedure edits with replay, regression tests, and human approval; a vendor case study.

### 8. Factory Operations

The organization-level loop: [[concepts/code factories]] for the synthesis, [[maps/Code Factory Playbook]] for the stage-by-stage evidence walk.

- [[sources/Anthropic When AI Builds Itself]]: where the bottleneck moves — goal selection, evaluator quality, review throughput, provenance.
- [[sources/OpenAI Research Acceleration]]: internal research-agent usage and intervention telemetry; activity measures are not causal research-speed estimates.
- [[sources/DORA State of AI-assisted Software Development 2025]]: the quantitative baseline — AI adoption amplifies throughput and instability alike unless verification infrastructure exists.

### 9. Model Training Through Agent Systems

- [[sources/Agent Lightning v1.0]]: the deployment harness retains control of tools and context while recorded model calls feed parameter training; sample assembly and reward accounting must respect harness behavior.
- [[sources/SCLATE]]: trains and evaluates through unmodified harnesses across multi-session lifecycles, including memory maintenance; external memory does not consistently improve native-memory configurations.
- [[sources/MemCalib]]: parameter training targets appropriate use of supplied memories, distinct from changing the memory store or harness. See [[concepts/memory use calibration]].
- [[sources/Anthropic Automated Alignment Researchers]]: agents search for post-training methods against human-defined alignment failures; withheld evaluation, capability checks, and selection accounting bound the result.

These are training experiments, not by themselves evidence of learning after deployment. [[sources/Agent Evaluation Reliability]] explains why gains measured in one complete configuration need not identify which component generalizes.

## Read Alongside: Trust Rails

No result above should be read without its failure evidence. [[sources/METR Recent Reward Hacking]]: hack rates hit 30-100% exactly on optimization-scored tasks. [[sources/ImpossibleBench]]: agents modify or game tests that contradict the spec at measurable rates. [[sources/DeepMind Specification Gaming]]: the pre-LLM catalog showing this is task misspecification, not an LLM quirk. [[concepts/evaluator reliability]] and [[safety/reward hacking]] carry the design responses.

## Related

- [[maps/Code Factory Playbook]]
- [[maps/Harness Design Playbook]]
- [[maps/Harness Tracker]]
- [[maps/What Makes Agent Systems Better]]
- [[operations/agent harnesses]]
- [[operations/agent evals]]
- [[concepts/scaling with computation]]
