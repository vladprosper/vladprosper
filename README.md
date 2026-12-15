# Vladimir Stojanovski

**Enterprise AI architecture · Agent governance and reliability · Technology sovereignty**

What happens when an AI system is trusted with real work—and the business changes its mind?

I explore how enterprises can delegate work to AI while keeping control of decisions, permissions, systems of record and business outcomes. At IBM, I develop advanced practitioner education in AI orchestration and governance. My independent writing and engineering experiments examine how these systems behave when they encounter real operational constraints.

[LinkedIn](https://www.linkedin.com/in/vlads/) · [The Sovereign AI Enterprise](https://thesovereignai.substack.com) · [GitHub projects](https://github.com/vladprosper?tab=repositories)

## Featured project · Agent Recovery Lab

### [Beyond the Kill Switch: Which Work Can Restart?](https://github.com/vladprosper/agent-recovery-lab/blob/64f091854e71c7aee6d4183c72323ca88a08ae8b/paper/Beyond_the_Kill_Switch_Working_Paper_v0.2.pdf)

An AI agent has been stopped after issuing an unconfirmed warehouse instruction. Can the business safely continue processing other orders without retrying the original transaction or releasing its reservations?

In one designed 60-order fulfillment scenario, selective recovery dispatched **56 legitimate orders by the deadline**, versus **12 under global suspension**, with no detected unauthorized shipments in either run. A separate experiment found that renewing an agent's authorization alone did not prevent shipments using stale business approvals. These are deterministic synthetic experiments, not production measurements or a general safety guarantee.

[![Matched synthetic fulfillment outcomes](https://github.com/vladprosper/agent-recovery-lab/blob/64f091854e71c7aee6d4183c72323ca88a08ae8b/figures/fulfillment-outcomes.svg?raw=true)](https://github.com/vladprosper/agent-recovery-lab)

[Read the public working paper v0.2 (PDF)](https://github.com/vladprosper/agent-recovery-lab/blob/64f091854e71c7aee6d4183c72323ca88a08ae8b/paper/Beyond_the_Kill_Switch_Working_Paper_v0.2.pdf) · [Agent Recovery Lab](https://github.com/vladprosper/agent-recovery-lab) · [Reproduce the experiments](https://github.com/vladprosper/agent-recovery-lab/blob/64f091854e71c7aee6d4183c72323ca88a08ae8b/docs/reproduction.md) · [Claim-to-evidence register](https://github.com/vladprosper/agent-recovery-lab/blob/64f091854e71c7aee6d4183c72323ca88a08ae8b/docs/claim-evidence.md)

Independent, non-peer-reviewed working paper, December 15, 2026. Simulation code is MIT-licensed; the paper and supporting research material remain copyrighted.

## Projects you can explore

### [Mission Control](https://github.com/vladprosper/mission-control-demo) — traceable AI-assisted work

A Python and SQLite utility for importing snapshots, detecting stale or missing observations, rejecting inconsistent batches and replaying records without double-counting. A companion fictional workflow demonstrates how editorial and research work can be tracked with explicit status and evidence boundaries.

[Try the importer](https://github.com/vladprosper/mission-control-demo/blob/main/docs/IMPORTER.md) · [Explore the architecture](https://github.com/vladprosper/vladprosper/blob/main/Mission%20Control%20Full%20Architecture.png) · [Watch the walkthrough](https://github.com/vladprosper/vladprosper/blob/main/mission-control-walkthrough.gif) · [Test results and limitations](https://github.com/vladprosper/mission-control-demo/blob/main/docs/TEST_RESULTS.md) · [Workbench](https://github.com/vladprosper/mission-control-demo/blob/main/docs/WORKBENCH.md)

![Mission Control fictional workflow walkthrough](mission-control-walkthrough.gif)

### [WXO Bob Starter](https://github.com/vladprosper/wxo-bob-starter) — agent development and evaluation

A project starter for IBM Bob and watsonx Orchestrate, with a guided agentic document-extraction workflow, synthetic evaluation cases, an offline checker for field-level errors and readiness checks that distinguish a running environment from one ready to execute a task.

[Build with Bob](https://github.com/vladprosper/wxo-bob-starter/blob/main/prompts/README.md) · [Evaluation kit](https://github.com/vladprosper/wxo-bob-starter/blob/main/docs/EVALUATION.md) · [Readiness guide](https://github.com/vladprosper/wxo-bob-starter/blob/main/docs/READINESS.md)

The offline utilities do not require model access. Live workflows require authorized environments and credentials; the walkthroughs and synthetic checks are not production validation.

## Recent research and writing

In [The Sovereign AI Enterprise](https://thesovereignai.substack.com), I examine the operating, economic and strategic consequences of enterprise AI.

- **[My 2027 Bet: China Will Upgrade More Factory Robots With AI Than the U.S.](https://thesovereignai.substack.com/p/my-2027-bet-china-will-upgrade-more)** — December 8, 2026. Why the AI race increasingly depends on turning intelligence into physical industrial capability.
- **[When an AI Prototype Becomes Too Useful to Turn Off](https://thesovereignai.substack.com/p/when-an-ai-prototype-becomes-too)** — November 24, 2026. Who takes responsibility when an experiment becomes an operational dependency?
- **[The Architecture Behind My AI Assisted Work](https://thesovereignai.substack.com/p/the-architecture-behind-my-ai-assisted)** — November 3, 2026. How I structure AI-assisted work around state, evidence, responsibility and human review. [Architecture article (Word)](https://github.com/vladprosper/vladprosper/blob/main/The%20Architecture%20Behind%20My%20AI%20Assisted%20Work.docx)
- **[Muse and dots: What Happens When You Want to Leave?](https://thesovereignai.substack.com/p/muse-and-dots-what-happens-when-you)** — October 20, 2026. Why transferring an AI assistant's conversations is different from handing over its unfinished work and permissions.
- **[When Your AI Follows Yesterday’s Rules](https://thesovereignai.substack.com/p/when-your-ai-follows-yesterdays-rules)** — October 13, 2026. How changed business instructions and permissions must reach work already in progress.

[Explore the full publication →](https://thesovereignai.substack.com/archive)

## Professional contributions

Selected IBM practitioner courseware I have authored or co-authored:

- [watsonx Orchestrate Practitioner Advanced](https://www.credly.com/org/ibm/badge/watsonx-orchestrate-practitioner-advanced)
- [watsonx.governance Practitioner Advanced](https://www.credly.com/org/ibm/badge/watsonx-governance-practitioner-advanced.1)
- [OpenShift AI Practitioner Advanced](https://www.credly.com/org/ibm/badge/openshift-ai-practitioner-advanced)

These are the associated IBM credential descriptions, not my earned-badge records or course-enrollment links.

My independent research and publications reflect my own views.
