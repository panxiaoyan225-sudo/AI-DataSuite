# Agentic Data-to-Intelligence Engine

*Repeatable • Reusable • Auditable*

I wanted to test a different question:  

> Can agents carry an entire workflow without human handoffs between tools?

So I built an agent-driven workflow that connects data ingestion, engineering, validation, analytical computation and local LLM-generated narratives to produce decision-ready intelligence.
<br>
**Then I put it into operation:** triggered by new data, reconciled on a schedule, audited, drift-monitored, and release-gated.

<p align="center">
  <img src="Data-to-Intelligence/Data-to-Intelligence.svg" alt="Agentic Data-to-Intelligence Architecture" style="max-width:100%;height:auto;"><br>
  <sub><b>Initial run:</b> human review and approve &nbsp;&nbsp;|&nbsp;&nbsp; <b>2+ runs:</b> drift-monitored → release (human review if needed) </sub>

</p>


[**Run log:**](https://panxiaoyan225-sudo.github.io/AI-DataSuite/Data-to-Intelligence/Output.html) Every step of the run, from data cleaning and reconciliation to validation, including what the pipeline refused to calculate and why.    
[**Audit findings:**](https://panxiaoyan225-sudo.github.io/AI-DataSuite/Data-to-Intelligence/audit_findings.md) What was checked, what was fixed, what was blocked, and why.

<b>*When the pipeline says no*</b> <br>
It blocks unsupported calculations, records limitations, and explains why.<br>
<b>*Knowing when not to calculate is part of reliable intelligence.*</b>

<h3>Why the agent does not rewrite the pipeline every run</h3>

<table width="100%" border="0" cellspacing="0" cellpadding="12">
  <tr>
    <td width="25%" valign="top" align="left">
      <b>Cost</b><br>
      <sub>Repeated token and execution costs.</sub>
    </td>
    <td width="25%" valign="top" align="left">
      <b>Consistency</b><br>
      <sub>Changing code. Inconsistent results.</sub>
    </td>
    <td width="25%" valign="top" align="left">
      <b>Risk</b><br>
      <sub>Broken logic. Corrupted outputs.</sub>
    </td>
    <td width="25%" valign="top" align="left">
      <b>Control</b><br>
      <sub>Silent changes. Weakened validation.</sub>
    </td>
  </tr>
</table>

Instead of rewriting, the agent follows an **execute–audit–monitor–evaluate–release** workflow, with human review when needed:

<img src="Data-to-Intelligence/Operation_Flow.svg" alt="Execute–Audit–Drift Gate Workflow" style="max-width:100%;height:auto;">


Human review only what the gate holds, and every release is logged: either released with no material change, or approved by human.

**Hybrid Streamhouse and Batch architecture: Two ways in, one workflow.**
- **Real-Time Streamhouse Layer - When data arrives:** a lightweight file watcher (Python `watchdog`) runs the computation and the drift check right away, and sends a Telegram alert when something looks wrong.
- **Scheduled Batch Audit Layer -  On a schedule:** the scheduled job re-runs the full integrity checks, reconciles historical records, and compiles the rolling summaries. It is the safety net.

Both paths run the same scripts, so a result doesn't depend on how the run started.

## Building this changed how I see the future of work

A report today usually passes through several tools and several people. If a system can carry that whole chain reliably, much of that routine work will change. I'd rather say that plainly than avoid it.

Making agents reliable takes deliberate work—there is no shortcut around guiding them to the right numbers. I have seen agents misread data and make mistakes just like humans. Someone still has to define the problem, test the assumptions, and correct the logic before the system can be trusted on its own.

**Let agents drive the workflow. Keep human judgment. Deliver trusted intelligence.**

## The work behind the Engine

- [Beyond RAG](https://github.com/panxiaoyan225-sudo/Agentic_RAG_Pipeline): Shifting agents from task executors into experiential partners that reason, decide, and act.
- [Reliable Human–AI Operating System](https://xiaoyanpan.com/Reliable_Human_AI_Operating_System_Arch.html): how responsibilities, knowledge boundaries, and human authority govern AI execution.
- [Governed Agentic System](https://xiaoyanpan.com/#governed-agentic-system): how distinct agents carry out assigned responsibilities and return work for human review.
- [Data-Driven Foresight](https://github.com/panxiaoyan225-sudo/Data-Driven-Foresight): how longitudinal data and statistical modelling support forward-looking intelligence.
- [Data Pipelines](https://github.com/panxiaoyan225-sudo/Data-Pipelines): how data is ingested, transformed, validated and prepared for reliable analysis.

The question behind all of this work:

> How to make agents useful and reliable in real organizations?

***The objective is not autonomy without limits. It is useful autonomy within a reliable human-defined operating model.***

<details>
<summary><b>Autonomous agents and orchestration</b></summary>

<img src="Multi_agents.png" alt="Multi-agent system architecture" width="800">

How distinct agents can carry out assigned responsibilities, coordinate through an orchestration layer, and return work for human review.

The emphasis is on more than agent execution:

- Defined responsibilities and operating boundaries.
- Coordination across agents and task stages.
- Human supervision and decision authority.
- Clear handling of outputs that require review.

See [Governed Agentic System](https://xiaoyanpan.com/#governed-agentic-system)

</details>

<details>
<summary><b>Reliable Human–AI Operating System</b></summary>

The operating-system framework extends beyond individual prompts or agents. It organizes the conditions under which AI work should be performed:

- **Mandate:** what the agent is authorized to do.
- **Knowledge:** what information and evidence it may use.
- **Method:** how the task should be approached.
- **Test:** how the result should be evaluated.
- **Supervision:** when human review or intervention is required.

The central principle is:

> AI can execute work. Only humans can own the consequences.

See [Reliable Human–AI Operating System](https://xiaoyanpan.com/Reliable_Human_AI_Operating_System_Arch.html)

</details>

<details>
<summary><b>Agentic RAG · Knowledge Retrieval and Evidence Evaluation</b></summary>

An agent is only as useful as the knowledge it can access and the evidence it uses: how an agent can move beyond simple similarity search to retrieve information purposefully, prioritize relevant sources, and evaluate supporting evidence before generating a response.

The implementation brings together:

- **Retrieval planning**: identifying what information is needed.
- **Source prioritization**: selecting relevant knowledge from available sources.
- **Semantic retrieval**: finding information through embeddings and vector search.
- **Evidence evaluation**: checking retrieved content before using it to formulate an answer.
- **Local execution**: keeping the retrieval and generation workflow within a local AI environment.

See [Agentic RAG](https://github.com/panxiaoyan225-sudo/Agentic_RAG_Pipeline)

</details>

<details>
<summary><b>Applied AI · From Language to Information</b></summary>

Connecting AI capabilities with information, analytical methods and practical tasks—not simply using models in isolation.

- **Language intelligence:** NLP-based sentiment analysis, text classification and speech processing using Transformers and Whisper.
- **Analytical applications:** financial analysis combining machine learning, LSTM-based modelling and AI-assisted market information retrieval.
- **Tool-enabled information retrieval:** applications that use external data sources and function calling to retrieve and compare information, including flight search.

</details>

<details>
<summary><b>Technical foundations</b></summary>

- **Development**: Python
- **Local AI**: Ollama
- **Agent and retrieval frameworks**: LangChain, ChromaDB
- **Embeddings and NLP**: Sentence Transformers, Hugging Face Transformers
- **Data and analytics**: pandas, NumPy, scikit-learn
- **Machine learning**: PyTorch
- **Information access**: APIs and function calling

</details>




<details>
<summary><b> Hybrid Streamhouse & Batch Architecture (Recent Upgrade)</b></summary>

- **Medallion Data Layers:** Continuous refinement moving through Bronze (raw ingestion), Silver (cleansed processing), and Gold (aggregations & drift checks).
- **Real-Time Streamhouse Layer (File Watcher):** A lightweight Python daemon using the `watchdog` library (`scripts/streamhouse_file_watcher.py`) continuously monitors inbound data directories (`expense_reports/`) for instant event triggers.
- **Scheduled Batch Audit Layer (Cron Reconciliation):** Managed by the OpenClaw scheduler (`computation_dynamic_mon_wed`), running Mondays and Wednesdays at 10:00 AM as a reliable periodic audit safety net.
- **Execution Workflow:** Inbound Data Drop -> Watchdog / Cron -> `Computation_dynamic.py` -> `drift_monitor.py --stage all` -> Telegram Notification.

</details>