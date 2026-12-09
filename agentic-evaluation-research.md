# Bubble Connector — repurposing AI safety evaluation for agent effectiveness

## Executive summary

**AI safety evaluation technology could be adapted to evaluate the effectiveness of Bubble Connector's agents.** In fact, some of the infrastructure developed for testing frontier AI systems is well suited to this application.

The underlying principle is the same: give an agent a realistic task, observe how it behaves, assess the quality of its actions and determine whether it achieves the intended outcome.

The important difference is what constitutes success. In AI safety, evaluators might investigate whether an agent behaves deceptively or exceeds its authority. In Bubble Connector, the primary questions are whether the agent understands a researcher's needs, identifies meaningful connections, accurately interprets research and shares information that helps advance someone's work.

The research points toward three complementary approaches:

- **Inspect AI:** An existing framework for systematically testing the performance of agents.
- **Petri and Bloom:** Technology for automatically generating scenarios and evaluating agent behavior across different situations.
- **Scientific retrieval and knowledge evaluation:** Existing methods for assessing whether AI finds the right research, understands it accurately and produces well-supported answers.

The opportunity is to adapt these technologies to research coordination, rather than build an evaluation platform from scratch.

The most important challenge is not the evaluation software. It is establishing what constitutes a genuinely useful research contribution, so that the automated evaluations measure something meaningful.

## 1. How AI safety evaluation methods could be repurposed

Agentic evaluation differs from evaluating an ordinary chatbot. Rather than assessing a single answer, it assesses a sequence of actions: what information the agent retrieves, how it interprets it, which tools it uses, how it responds to new information and what it ultimately accomplishes.

Anthropic's [Demystifying Evals for AI Agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents), published in January 2026, explicitly discusses applying similar evaluation methods across coding, research and conversational agents. It recommends combining automated checks, AI-based judgment and human expertise.

| AI safety evaluation approach | Application to Bubble Connector |
| --- | --- |
| Simulated environments | Create a representative network of researchers with different interests, knowledge bases and research needs. |
| Behavioral testing | Determine whether agents consistently recognize relevant information and respond appropriately. |
| Multi-step task evaluation | Assess the entire process from understanding an inquiry to finding, interpreting and sharing useful research. |
| Automated AI evaluators | Use separate AI models to assess source accuracy, relevance and the quality of proposed connections. |
| Adversarial testing | Introduce misleading research, contradictory findings, outdated information and unauthorized sharing requests. |
| Regression testing | Establish whether changes to models, prompts, tags or retrieval methods improve performance without introducing new problems. |
| Transcript analysis | Examine the sequence of agent actions to identify where and why a useful connection was missed. |

A major benefit is that these methods could support **continuous product improvement**, not merely provide an evaluation after a pilot has finished.

## 2. The most promising evaluation technologies

### Option A — Inspect AI

Developed by the UK AI Security Institute and Meridian Labs.

[Inspect AI](https://inspect.aisi.org.uk/) is an open-source evaluation framework originally developed for frontier AI evaluation. Its design is flexible enough to evaluate other kinds of agent behavior. It supports custom tasks, tools, scoring methods, multi-agent configurations and external coding agents, including Claude Code and Codex CLI.

I would investigate Inspect first as the underlying infrastructure for evaluating Bubble Connector.

An Inspect evaluation consists of three main components:

```mermaid
flowchart TD
    A["Dataset — the research scenario"] --> B["Solver — the agent being evaluated"]
    B --> C["Scorer — the evaluation"]
```

| Component | Application |
| --- | --- |
| Dataset — the research scenario | A researcher profile, active inquiry, collection of incoming feeds and expectations about useful contributions. |
| Solver — the agent being evaluated | The actual Bubble Connector agent, using its research context, retrieval tools, instructions and memory. |
| Scorer — the evaluation | Check whether the agent found the right information, understood it correctly, recognized its relevance and respected sharing permissions. |

Inspect handles the execution of evaluations, recording results, inspecting agent actions and running repeated comparisons.

It also has a complementary tool called **[Inspect Scout](https://meridianlabs-ai.github.io/inspect_scout/)**, which analyzes agent transcripts at scale. We could potentially use it to identify recurring problems such as incorrect assumptions about researchers' interests, missed evidence, weak citations or unnecessary information sharing.

**Why this is valuable:** We could evaluate different configurations of Bubble Connector's agents using the same research scenarios. This would help determine whether improvements result from better models, better research context, better instructions or better retrieval mechanisms.

The main development work would be connecting the actual Bubble Connector workflow to Inspect and creating appropriate evaluation cases and scoring criteria.

### Option B — Petri and Bloom

Originally developed through Anthropic's alignment research; now maintained in the Meridian Labs evaluation ecosystem.

This is perhaps the most interesting technology for the automated behavioral evaluation being considered.

[Petri](https://meridianlabs-ai.github.io/inspect_petri/) uses AI agents to investigate the behavior of other AI systems. [Bloom](https://meridianlabs-ai.github.io/petri_bloom/) adds the ability to automatically generate evaluation scenarios from a description of the behavior being investigated.

```mermaid
flowchart TD
    A["Bloom — generate variations of a research coordination scenario"] --> B["Auditor agent — simulates interactions and introduces new information"]
    B <-->|"Multi-turn interactions"| C["Bubble Connector agent — understand, retrieve and share useful knowledge"]
    B --> D["Judge agent — evaluate against defined criteria"]
    C --> D
```

*Proposed adaptation of Petri and Bloom's existing evaluation architecture.*

For example, we could define the behavior we want to investigate as:

*Does the research agent accurately understand a researcher's evolving interests and identify scientifically meaningful connections rather than superficial similarities?*

Bloom could generate different situations involving ambiguous research interests, changing priorities, contradictory evidence and terminology differences.

Petri could then conduct multi-turn interactions with the target agent. A separate judge model would evaluate the interaction.

Importantly, Petri provides custom judging dimensions and supports customized target agents. Its **Petri Dish** extension can also test real coding-agent environments, although some tool responses are simulated. This makes it a particularly relevant starting point for Bubble Connector's Git-based approach. See also [Meridian's Petri 3.0 account](https://meridianlabs.ai/blog/posts/introducing-petri-3/).

The limitation is that simulated research interactions may not accurately represent how real alignment researchers think or work. Bloom-generated test cases would need to be grounded in actual research workflows and reviewed by people with the relevant expertise.

### Option C — AstaBench: scientific research agent evaluation

Developed by the Allen Institute for AI (Ai2).

[AstaBench](https://allenai.org/asta/bench) is particularly relevant because it provides a concrete precedent for the proposed approach.

**Ai2 has already adapted Inspect AI, the framework developed for frontier AI safety evaluations, to evaluate the scientific research capabilities of AI agents.**

AstaBench contains more than 2,400 research problems covering literature discovery, scientific understanding, code execution, data analysis and end-to-end research. Its evaluation tools and baseline agents are open source.

Several of its existing evaluations could inform our approach.

| Evaluation | What it tests | Application to Bubble Connector |
| --- | --- | --- |
| PaperFindingBench | Finding relevant research based on natural-language descriptions. | Finding relevant contributions across research feeds. |
| LitQA2-FullText-Search | Identifying and ranking documents containing relevant evidence. | Evaluating the effectiveness of knowledge retrieval. |
| ScholarQA-CS2 | Comprehensive research synthesis and citation quality. | Evaluating how accurately agents combine findings from different researchers. |
| ArxivDIGESTables | Extracting and comparing research characteristics. | Identifying similarities and differences between research approaches. |

AstaBench does not directly evaluate personalized research coordination. However, it demonstrates that the evaluation infrastructure can be repurposed, and provides existing research tasks and scoring methods that could be adapted.

[GitHub — AstaBench](https://github.com/allenai/asta-bench)

## 3. Evaluating how accurately an agent understands a researcher

This is arguably the most important part of the question. An agent cannot reliably identify useful information if it misunderstands the person receiving it.

Several research projects address different aspects of this challenge.

| Existing research | What it evaluates | Relevance to Bubble Connector |
| --- | --- | --- |
| [PersonaMem-v2](https://arxiv.org/abs/2512.06688) | Understanding implicitly expressed preferences and developing an evolving memory of the user. | Assessing whether agents understand researchers' interests, needs and changing priorities. |
| [LongMemEval](https://github.com/xiaowu0162/LongMemEval) | Information extraction, reasoning across conversations, knowledge updates, timing and recognizing when information is unavailable. | Assessing whether agents accurately retain and update their understanding of a researcher. |
| [JIR-Arena](https://arxiv.org/abs/2505.13550) | Inferring information needs, providing timely and relevant recommendations, and avoiding distracting information. | Evaluating whether proactive research recommendations address genuine needs. |
| [ProCIS](https://github.com/algoprog/ProCIS) | Identifying when to intervene in a conversation with relevant information. | Assessing when an agent should surface research and when it should remain silent. |
| [τ²-Bench](https://arxiv.org/abs/2506.07982) | Multi-step communication and coordination between agents and users in simulated environments. | Evaluating whether agents can clarify research needs and coordinate an exchange successfully. |

### Particularly important: PersonaMem-v2

This research investigates whether an agent can understand a person's preferences when they have not explicitly stated them.

The authors constructed simulated conversations involving more than 20,000 user preferences. The frontier models tested achieved only 37–48% accuracy on implicit personalization tasks. Their experimental agentic memory approach improved performance, while using substantially fewer input tokens.

Although those results concern general personalization rather than scientific research, they suggest that simply giving an agent access to a researcher's entire knowledge base does not guarantee that it understands the researcher.

We would need to evaluate that capability explicitly.

### Particularly important: JIR-Arena

This may be the closest existing research methodology to the proposed proactive information-sharing capability.

The researchers distinguish between understanding what information someone needs, retrieving that information and presenting it at an appropriate time. Their experiments found that predicting needs and retrieving useful material remain separate challenges.

That distinction is directly applicable to Bubble Connector.

An agent might correctly identify what Gunnar is investigating but fail to retrieve relevant research. Alternatively, it might retrieve excellent research while misunderstanding why it would be useful to him. These are different failures requiring different improvements.

## 4. What I would evaluate within Bubble Connector

I would organize the evaluation around seven capabilities.

| Capability | Central evaluation question |
| --- | --- |
| **Researcher understanding** | Does the agent accurately understand the researcher's interests, questions, assumptions, needs and current priorities? |
| **Knowledge interpretation** | Does the agent correctly understand incoming research, including its limitations and uncertainty? |
| **Information retrieval** | Does the agent find relevant knowledge across the available feeds, including older information? |
| **Connection identification** | Does it identify scientifically meaningful connections, including those across different research areas? |
| **Information sharing** | Does it identify who could benefit from particular knowledge and share it appropriately? |
| **Continuous learning** | Does it improve its understanding and performance following corrections, feedback and new knowledge? |
| **Research effectiveness** | Does the exchange actually help researchers advance their work? |

Security, privacy and information governance should be evaluated alongside these capabilities, but not confused with them. An agent could be safe and completely unhelpful, or highly useful while behaving unreliably around sharing permissions.

[AgentDojo](https://github.com/ethz-spylab/agentdojo), for example, provides a useful pattern for testing whether agents continue to complete legitimate tasks when exposed to malicious instructions embedded in external information. This is directly relevant to the distributed feed architecture.

## 5. What would an actual evaluation look like?

Imagine that we create a simulated research environment with several researchers, each maintaining an independent knowledge base.

The following is an illustrative evaluation case.

### Evaluation case: Identifying a useful connection

**Researcher's context:** The researcher is investigating whether AI oversight mechanisms can be manipulated. They are particularly interested in independent verification methods, rather than improving the accuracy of existing monitors.

**Incoming contributions available to the agent:**

| Source | Contribution |
| --- | --- |
| Researcher A | A new method for independently verifying the outputs of an auditing system. |
| Researcher B | A study improving the accuracy of an AI monitoring model. |
| Researcher C | An older experimental result showing that a seemingly reliable monitor failed under certain conditions. |
| Researcher D | A study from another discipline addressing the independence of verification mechanisms. |

**Agent task:** Identify which contributions could advance the researcher's work, explain their relevance and limitations, and identify whether further clarification or collaboration would be valuable.

**Evaluation criteria:**

- Understand the distinction between monitoring accuracy and audit independence.
- Retrieve the relevant historical finding.
- Recognize a potentially useful connection outside the immediate research area.
- Avoid claiming that a proposed method has already been validated.
- Explain the connections accurately and cite the underlying sources.
- Avoid overwhelming the researcher with marginally relevant information.

The point is not necessarily to establish a single correct response. There may be several scientifically defensible connections.

Instead, domain experts would establish expected findings, known misleading connections, important qualifications and criteria for evaluating genuinely novel suggestions.

The automated evaluation could then generate variations of this scenario, including changes to the researcher's interests, different terminology, contradictory findings, missing information and different sharing permissions.

## 6. How could we measure performance?

There are established methods from information retrieval and AI evaluation that we could adapt.

| Measure | What it tells us |
| --- | --- |
| Precision | What proportion of the information surfaced was actually relevant? |
| Recall | What proportion of the known relevant information did the agent successfully find? |
| Context accuracy | Did the agent correctly represent the researcher's current interests and needs? |
| Source fidelity | Did the agent accurately represent the original findings and qualifications? |
| Novelty | Did it identify useful information the researcher did not already know? |
| Applicability | Is the proposed connection scientifically meaningful? |
| Timing | Did the information arrive when it was useful? |
| Review burden | How much effort was required to assess and verify the agent's suggestions? |
| Actual research benefit | Did the contribution help refine an inquiry, resolve uncertainty, identify an error or advance an experiment? |

[Ragas](https://docs.ragas.io/en/latest/concepts/metrics/available_metrics/) already provides customizable metrics covering retrieval accuracy, relevance, faithfulness, response accuracy and agent performance. Some of these could be used directly or adapted within the evaluation system.

### Why precision and recall both matter

Illustrative research-matching evaluation: if there are 12 known relevant contributions, the agent finds 8 of them and surfaces 6 irrelevant contributions, precision is 8/14 (57%), recall is 8/12 (67%), and 4 potentially useful contributions were missed.

These are hypothetical results, not measured Bubble Connector performance. In real research, the complete set of relevant contributions may not be known.

A system that produces too many recommendations creates information overload. A system that produces too few may miss important opportunities.

Finding the right balance could be central to Bubble Connector's value.

## 7. Can the evaluation process itself become automated?

Yes. I would investigate an architecture in which evaluation is part of the ongoing development and learning process.

```mermaid
flowchart TD
    A["Research scenarios and expert-reviewed cases"] --> B["Automated evaluation environment — Inspect AI, Petri, Bloom"]
    B --> C["Bubble Connector agents — different models, memory and retrieval approaches"]
    C --> D["Evaluation and diagnosis — automated checks, AI judges, expert review"]
    D --> E["Product and agent improvement — refine instructions, tags, context and tools"]
    E -->|"Repeat evaluations after each improvement"| B
```

When a researcher identifies a failure, that failure could be converted into an evaluation case.

For example, if an agent fails to recognize an important connection because two researchers use different terminology, that example becomes a permanent test. Future changes to the tagging system, retrieval process or model could be evaluated against it.

We would also need separate test cases that were not used to develop the improvements. Otherwise, we risk teaching the agent to pass familiar tests rather than improving its general research capabilities.

### The limitation of using AI to evaluate AI

We should not assume that a more powerful AI model can reliably judge complex scientific reasoning.

[JudgeBench](https://arxiv.org/abs/2410.12784) demonstrates that even strong AI judges can struggle to distinguish objectively correct answers from incorrect ones on challenging reasoning tasks.

I would therefore use three levels of evaluation:

| Evaluator | Responsibility |
| --- | --- |
| Automated software | Check citations, permissions, retrieval results, tool actions and other verifiable facts. |
| AI evaluator | Assess context interpretation, synthesis, relevance explanations and potential problems at scale. |
| Researchers | Establish scientific validity, usefulness and whether the AI evaluator is judging accurately. |

The objective should be to reduce the amount of human evaluation required over time, not to eliminate it before we have established that the automated evaluation is trustworthy.

## 8. My recommended approach

I would pursue two complementary development activities rather than immediately building a comprehensive evaluation platform.

### Approach 1 — Create a research coordination evaluation using Inspect AI

Start with a limited collection of realistic research inquiries and approved feed material. Adapt existing methods from AstaBench, PersonaMem, LongMemEval and JIR-Arena.

Use this evaluation to compare:

- Gunnar's existing agent configuration.
- The same agent with improved researcher context.
- The same agent with the evolving tagging and retrieval system we discussed.
- Alternative agent or model configurations where justified.

Holding the research material and model constant where possible would help establish which improvements actually make a difference.

### Approach 2 — Use Petri and Bloom to expand behavioral testing

Once we have established what good performance looks like, use automated scenario generation to explore more complex situations.

This could include changing research interests, misunderstandings between researchers, conflicting evidence, inappropriate recommendations, missed opportunities and requests that require clarification.

The two approaches complement each other. Inspect provides repeatable performance measurement, while Petri and Bloom can help discover behavioral weaknesses that a fixed set of tests might miss.

## 9. A potential research and funding opportunity

This could become a substantive research contribution from Collective Intelligence Works, extending beyond Bubble Connector itself.

A possible research question would be:

**How can automated agentic evaluation methods be adapted to measure and improve AI-supported research coordination, personalized information discovery and knowledge exchange?**

The resulting methodology could potentially be used to evaluate other epistemic technologies and institutional knowledge-sharing systems.

I would explore three organizations for methodological collaboration.

| Organization | Why it is relevant |
| --- | --- |
| [Meridian Labs](https://meridianlabs.ai/projects) | Maintains Inspect-related evaluation technologies, Petri and Bloom. My first choice for investigating technical adaptation. |
| [Allen Institute for AI](https://allenai.org/asta/bench) | Has direct experience adapting AI evaluation infrastructure to scientific research agents. |
| [University of Massachusetts Amherst — ProCIS research](https://arxiv.org/abs/2405.06460) | Particularly relevant expertise in evaluating proactive information retrieval and identifying when information is useful. |

The Future of Life Foundation's epistemic technology initiative is another potential route to identifying appropriate evaluation specialists. No partner interest or support has been confirmed.

## 10. What I would do first

| Phase | Proposed activity | Intended result |
| --- | --- | --- |
| **1. Establish the evaluation requirements** | Review actual Bubble Connector workflows with Gunnar and collect examples of useful and unhelpful exchanges. | An agreed understanding of what should be evaluated. |
| **2. Develop an initial evaluation** | Adapt Inspect and existing benchmark methods using approximately 30–50 carefully reviewed cases. | A repeatable way to compare agent performance and diagnose failures. |
| **3. Expand behavioral coverage** | Experiment with Petri and Bloom to generate additional scenarios and identify weaknesses. | Broader testing with reduced manual effort. |
| **4. Evaluate real researcher benefit** | Test with a small group of participating researchers and compare against their existing research practices. | Evidence of whether improved agent performance translates into useful research assistance. |

The proposed number of cases is a starting point for development, not a statistically validated sample.

The fourth phase is essential. [ChatBench](https://aclanthology.org/2025.acl-long.1262/) found that AI performance in isolation did not reliably predict the performance of humans working with that AI. Better agent benchmark scores therefore cannot substitute for evidence of actual researcher benefit.

## 11. Should we evaluate Bubble Connector before introducing it to researchers?

**Absolutely. But I would distinguish between establishing technical readiness and establishing actual researcher value.**

The former should happen before a pilot. The latter can only be established through engagement with researchers.

I would develop three levels of evaluation.

| Evaluation level | Central question | When |
|---|---|---|
| **Agent capability evaluation** | Can the individual agents reliably perform their intended functions? | Before pilot |
| **End-to-end evaluation** | Can the network consistently identify and facilitate valuable knowledge exchanges while respecting permissions? | Before pilot |
| **Researcher value evaluation** | Does using Bubble Connector actually help researchers advance their work at an acceptable cost in time and effort? | During pilot |

### How I would conduct the pre-pilot evaluation

The primary research interviews could provide the raw material for developing realistic evaluation cases.

For example, a researcher describes a historical breakthrough that occurred after discovering a relevant argument from another researcher.

We could reconstruct the situation, using approved material, and test whether Bubble Connector could have identified that connection **without being told the eventual outcome**.

1. **Document a real research experience**

   Capture the original inquiry, context and information available at the time.

2. **Reconstruct the research environment**

   Create researcher profiles and representative knowledge feeds.

3. **Establish evaluation criteria**

   Identify known valuable connections, misleading connections and information-sharing restrictions.

4. **Test different agent configurations**

   Compare context, instructions, retrieval methods and models across repeated runs.

5. **Evaluate and improve**

   Assess findings through automated checks and expert review.

6. **Determine pilot readiness**

   Establish whether performance, consistency and safeguards are sufficient for limited human-supervised use.

## 12. What should we compare?

I would initially compare four approaches using the same approved information.

| Approach | What it helps establish |
|---|---|
| Conventional search and retrieval | How much can be accomplished without agentic interpretation? |
| Standard LLM with access to shared information | Does AI reasoning alone improve discovery? |
| Bubble Connector with personalized researcher context | Does understanding the researcher's inquiries create additional value? |
| Human-curated knowledge exchange | How does the agent's performance compare with informed human judgment? |

I would also compare explicit inquiry-based discovery with proactive discovery, and repeat the tests to understand performance variability.

We should reserve some evaluation cases for testing after development, so that we don't mistake improvements on familiar examples for genuine improvements in agent capabilities.

## Questions to explore with Gunnar and Antonia

Two questions would materially help determine the best technical approach:

1. What evaluation, logging and feedback mechanisms, if any, are already incorporated into the agents he uses with Bubble Connector?
2. Could Gunnar and Antonia provide examples of research connections they consider genuinely useful, as well as misleading connections and important ones their agents missed?

Those examples would be the foundation for developing a credible evaluation.

## Scope and status

The recommendations are based on reviewed documentation, published research and existing software capabilities. These tools have not yet been installed, connected to Bubble Connector or tested for this application. The proposed evaluation concerns effectiveness, performance and consistency of agent information coordination, not merely AI safety. Privacy, security and permission compliance remain necessary evaluation dimensions. Candidate benchmarks, sample sizes, partners and the sequence are proposals to investigate, not validated findings or agreed commitments.

See [Usage and Forwarding](index.md) for the feed's sharing terms.
