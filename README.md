# Vladimir Stojanovski

**Enterprise AI architecture · Agent governance and reliability · Technology sovereignty**

What happens when an AI system is trusted with real work—and the business changes its mind?

I explore how enterprises can delegate work to AI while keeping control of decisions, permissions, systems of record and business outcomes. At IBM, I develop advanced practitioner education in AI orchestration and governance. My independent writing and engineering experiments examine how these systems behave when they encounter real operational constraints.

[LinkedIn](https://www.linkedin.com/in/vlads/) · [The Sovereign AI Enterprise](https://thesovereignai.substack.com) · [GitHub projects](https://github.com/vladprosper?tab=repositories)

## Choose your question

- **Which work can safely restart after an agent fails?** [Agent Recovery Lab](https://github.com/vladprosper/agent-recovery-lab)
- **Which model can meet the requirements of this job?** [Local AI Benchmark](https://github.com/vladprosper/local-ai-benchmark)
- **Which business decisions change when I replace a model?** [AI Upgrade Lab](https://github.com/vladprosper/ai-upgrade-lab)
- **How do I build and test a document-extraction agent?** [WXO Bob Starter](https://github.com/vladprosper/wxo-bob-starter)
- **Which project updates can I still rely on?** [Mission Control](https://github.com/vladprosper/mission-control-demo)

## Featured project · Agent Recovery Lab

### [Beyond the Kill Switch: Which Work Can Restart?](https://doi.org/10.5281/zenodo.25863246)

An AI agent has been stopped after issuing an unconfirmed warehouse instruction. Can the business safely continue processing other orders without retrying the original transaction or releasing its reservations?

In one designed 60-order fulfillment scenario, selective recovery dispatched **56 legitimate orders by the deadline**, versus **12 under global suspension**, with no detected unauthorized shipments in either run. A separate experiment found that renewing an agent's authorization alone did not prevent shipments using stale business approvals.

[![Matched synthetic fulfillment outcomes](https://github.com/vladprosper/agent-recovery-lab/blob/bb8886ee74be29e8ebe1abddc80b20818b4d5ea5/figures/fulfillment-outcomes.svg?raw=true)](https://github.com/vladprosper/agent-recovery-lab)

[Read the revised working paper v0.6 (Zenodo)](https://doi.org/10.5281/zenodo.25863246) · [Original v0.4 PDF](https://github.com/vladprosper/agent-recovery-lab/blob/bb8886ee74be29e8ebe1abddc80b20818b4d5ea5/paper/Beyond_the_Kill_Switch_Working_Paper_v0.4.pdf) · [Agent Recovery Lab](https://github.com/vladprosper/agent-recovery-lab) · [Reproduce the experiments](https://github.com/vladprosper/agent-recovery-lab/blob/bb8886ee74be29e8ebe1abddc80b20818b4d5ea5/docs/reproduction.md) · [Claim-to-evidence register](https://github.com/vladprosper/agent-recovery-lab/blob/bb8886ee74be29e8ebe1abddc80b20818b4d5ea5/docs/claim-evidence.md)

Independent, non-peer-reviewed working paper, first published December 15, 2026; revised January 1, 2027. Simulation code is MIT-licensed; the paper and supporting research material remain copyrighted.

## Featured project · Local AI Benchmark

### [Which model fits the job?](https://vladprosper.github.io/local-ai-benchmark/)

I tested **five local AI models on the same Mac**. Only 11 of 75 replies passed every check. Another 12 had the right values and citations but missed the required format. If a person is reading the answer, would you count them?

**[Try the interactive dashboard →](https://vladprosper.github.io/local-ai-benchmark/)** · Change the rules, compare all five models and inspect the replies. No installation required.

[![Interactive dashboard comparing five models. Allowing other formats raises the total from 11 to 23 accepted replies.](https://github.com/vladprosper/local-ai-benchmark/blob/690e4327388f0a375302c3a3f9c1f12633a55693/examples/dashboard.svg?raw=true)](https://vladprosper.github.io/local-ai-benchmark/)

Select **Refunds** to compare just that job. Qwen3.5 9B passed all six reference trials and missed at least one requirement on every refund trial.

<details>
<summary>See the $82 refund example and all 75 original trials</summary>

The customer wants **$82** back. With a $70 limit, a director has to review the request. Qwen3.5 4B passed that test twice. With a $90 limit, the refund qualifies for automatic approval. Ministral 3 3B passed that one twice.

[![Each circle is one trial. Qwen3.5 9B passed all six reference trials. Qwen3.5 4B and Ministral 3 3B each passed two different refund trials. Dollar signs are illustrative.](https://github.com/vladprosper/local-ai-benchmark/blob/54f1dc84f62771b88f4415095984cbe73f720cc0/examples/trials.svg?raw=true)](https://github.com/vladprosper/local-ai-benchmark/blob/main/examples/RESULTS.md)

</details>

### Why I’d try IBM Granite first for cited research

In my earlier Fieldbook 2.0 benchmark, **Granite 4.1 3B paired 5 of 6 facts with the right citations**. Gemma came closest with 3. For writing, I’d start with Gemma or Qwen3.5 9B. Each scored 12/20 on the two writing tasks in that same test, ahead of Granite’s 10/20.

[![Fieldbook 2.0 results for all five models. Granite scored 66.7 out of 100 overall and correctly cited five of six facts.](https://github.com/vladprosper/local-ai-benchmark/blob/54f1dc84f62771b88f4415095984cbe73f720cc0/examples/fieldbook-2.svg?raw=true)](https://github.com/vladprosper/local-ai-benchmark/blob/main/examples/RESULTS.md#what-happened-when-i-changed-the-benchmark)

The newer test used different tasks and scoring. When I asked where to find a rope, Granite gave me the right bin, shelf, key number and source three times, each in under 0.4 seconds. My software rejected all three replies because Granite used commas. [Compare all five models on that lookup](https://github.com/vladprosper/local-ai-benchmark/blob/main/examples/RESULTS.md#what-granite-got-right)

Replay **75 recorded responses** from the Fieldbook 4.3 sample offline, or run your own questions with Ollama. Inspect the values, citations, format and timing separately.

[Try Local AI Benchmark](https://github.com/vladprosper/local-ai-benchmark) · [Reproduce the benchmark](https://github.com/vladprosper/local-ai-benchmark/blob/main/REPRODUCING.md) · [Compare results by job](https://github.com/vladprosper/local-ai-benchmark/blob/main/examples/RESULTS.md) · [See the Mac architecture](https://github.com/vladprosper/local-ai-benchmark/blob/main/examples/mac-architecture.svg) · [Check the method](https://github.com/vladprosper/local-ai-benchmark/blob/main/METHOD.md)

## Featured project · AI Upgrade Lab

### [Same score. Eight different outcomes.](https://vladprosper.github.io/ai-upgrade-lab/)

I gave IBM Granite 4.1 3B and Qwen3.5 4B the same 12 synthetic refund cases. With generic advice, both scored **7/12**. If I switched from Granite to Qwen, I’d fix four mistakes and introduce four others.

[![Recorded results with generic advice. Granite alone passed four cases, Qwen alone passed four, both passed three and both missed one. Open the interactive comparison.](https://github.com/vladprosper/ai-upgrade-lab/blob/2c013faeadd225c13c812a6fd56e82702a8f1557/examples/recorded.svg?raw=true)](https://vladprosper.github.io/ai-upgrade-lab/)

**Granite got the $44 keyboard refund right on all nine attempts.** The customer qualified on day 30 because the return window started at delivery. Across all 36 combinations of case and prompt, Granite repeated the same choice on all three tries. That consistency also made its mistakes easy to spot. On **R09**, both models missed the need to hold a refund when the shipping cost was unknown.

[**Explore the 216 recorded replies →**](https://vladprosper.github.io/ai-upgrade-lab/) · [Run the kit](https://github.com/vladprosper/ai-upgrade-lab) · [Check the evidence](https://github.com/vladprosper/ai-upgrade-lab/blob/main/RESULTS.md)

Switch to **Team checklist**. Granite passed 9 of 12 and Qwen passed 10. Both gained three cases over policy alone, but only one improvement overlapped.

## Projects you can explore

### [Mission Control](https://github.com/vladprosper/mission-control-demo) — traceable AI-assisted work

A Python and SQLite utility for importing snapshots, detecting stale or missing observations, rejecting inconsistent batches and replaying records without double-counting. A companion fictional workflow demonstrates how editorial and research work can be tracked with explicit status and evidence boundaries.

[Try the importer](https://github.com/vladprosper/mission-control-demo/blob/main/docs/IMPORTER.md) · [Explore the architecture](https://github.com/vladprosper/vladprosper/blob/main/Mission%20Control%20Full%20Architecture.png) · [Watch the walkthrough](https://github.com/vladprosper/vladprosper/blob/main/mission-control-walkthrough.gif) · [Test results and limitations](https://github.com/vladprosper/mission-control-demo/blob/main/docs/TEST_RESULTS.md) · [Workbench](https://github.com/vladprosper/mission-control-demo/blob/main/docs/WORKBENCH.md)

![Mission Control fictional workflow walkthrough](mission-control-walkthrough.gif)

### [WXO Bob Starter](https://github.com/vladprosper/wxo-bob-starter) — agent development and evaluation

A project starter for IBM Bob and watsonx Orchestrate, with a guided agentic document-extraction workflow, synthetic evaluation cases, an offline checker for field-level errors and readiness checks that distinguish a running environment from one ready to execute a task.

A synthetic bill shows why valid JSON can still be wrong. The sample response puts new charges in the total due field. Across six hand-built test responses, **33 of 36 fields matched, but only three cases passed**.

[![Field-by-field evaluation of six synthetic cases. The three errors involve the total due, leading zeros and an instruction printed in the document.](https://github.com/vladprosper/wxo-bob-starter/blob/214adc9db89bf0571ae6fbd1a147e116c638e820/docs/extraction-check.svg?raw=true)](https://github.com/vladprosper/wxo-bob-starter/blob/main/docs/EVALUATION.md)

[Build with Bob](https://github.com/vladprosper/wxo-bob-starter/blob/main/prompts/README.md) · [Evaluation kit](https://github.com/vladprosper/wxo-bob-starter/blob/main/docs/EVALUATION.md) · [Readiness guide](https://github.com/vladprosper/wxo-bob-starter/blob/main/docs/READINESS.md)

The offline utilities do not require model access. Live workflows require authorized environments and credentials; the walkthroughs and synthetic checks are not production validation.

## What I’m exploring next

### Future judge evaluation project

**Research idea.** Two AI graders can agree and still be wrong. I’d like to compare their judgments with known answers to find out which mistakes both graders overlook.

## Working papers on Zenodo

I conducted these studies independently. None has been peer reviewed.

| Question | Paper and evidence |
| --- | --- |
| Would I give the winner the job? | [When the Highest-Scoring AI Fails the Acceptance Test, v1.1](https://doi.org/10.5281/zenodo.25863272) ([v1.0](https://doi.org/10.5281/zenodo.25528088)) compares five models on 24 tasks. The public dashboard above uses five of those tasks. |
| Would I keep the correction? | [Do AI Corrections Transfer?, v1.1](https://doi.org/10.5281/zenodo.25863271) ([v1.0](https://doi.org/10.5281/zenodo.25528292)) tests eight reminders on 40 new problems, separate from the refund exercise in AI Upgrade Lab. |
| Which orders can proceed after a stop? | [Beyond the Kill Switch, v0.6](https://doi.org/10.5281/zenodo.25863246) ([v0.4](https://doi.org/10.5281/zenodo.25528347)) follows orders through approval, warehouse release and pickup in scripted simulations. |

## Recent research and writing

In [The Sovereign AI Enterprise](https://thesovereignai.substack.com), I examine the operating, economic and strategic consequences of enterprise AI.

- **[Is Your Company Learning the Wrong Lessons From AI?](https://thesovereignai.substack.com/p/is-your-company-learning-the-wrong)** — December 29, 2026. Do your corrections to past AI mistakes help the system make better decisions on unfamiliar work?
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
