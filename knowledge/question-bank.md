# Question bank with answer keys

These are examples of the kinds of questions an exam might ask. The interviewer may reuse, rephrase or combine them, or write new ones from the knowledge files. The answer keys list the **points a good answer should contain**. Answers don't need to match word for word.

Levels: **L1 = basic understanding** (definitions), **L2 = applied** (explain how or why, compare), **L3 = advanced** (business scenario, trade-offs, combining several concepts).
Source codes: K = 00-karpathy, F = 01-foundations, A = 02-agents-and-integration, S = 03-systems-safety-evaluation-business, C = 04-anthropic-capabilities-limitations.

---

## Level 1 — basic understanding

1. **What is a large language model?** (F2, K)
   Key points: a foundation model trained on huge amounts of text, pre-trained with self-supervision to **predict the next token**; it has billions of parameters; it is built on the transformer architecture.
2. **How do AI, machine learning, deep learning and generative AI relate to each other?** (F1)
   Key points: they are nested subsets (AI ⊃ ML ⊃ DL ⊃ GenAI). ML learns from data instead of explicit programming. DL uses multi-layer neural networks. GenAI generates new content using foundation models.
3. **What is a token?** (F4, K)
   Key points: the unit of text a model processes. It can be a character, part of a word, a word or a short phrase, and a tokenizer creates them. Roughly 1.5 tokens per English word; the vocabulary is about 100k tokens for GPT-4.
4. **What is a context window?** (F4, A16)
   Key points: the model's working memory, meaning the maximum number of tokens it can attend to at once (prompt, responses, system prompt, documents, RAG content). It is measured in tokens; when it overflows, early content is lost.
5. **What is a hallucination?** (F5, K)
   Key points: output that is plausible-sounding but factually wrong or inconsistent. The model predicts plausible text, not verified truth. Example types: factual or prompt contradiction.
6. **What does "deterministic" vs "probabilistic" mean?** (F6)
   Key points: deterministic means the same input always gives the same output (rules engines). Probabilistic means the output is sampled from a probability distribution, so it can vary (LLMs and agents).
7. **What is an embedding?** (F7)
   Key points: a numeric vector representing words or data so that similar meanings are close together in vector space. It is needed because ML models need numbers.
8. **What is RAG?** (F9)
   Key points: retrieval-augmented generation. The system retrieves relevant content from a data store, adds it to the prompt with the question, and then generates the answer. This makes answers more current and grounded, with sources.
9. **What is an AI agent?** (A13)
   Key points: a system where an LLM controls the logic. It **reasons and plans**, **acts with tools** and **uses memory**, working toward a goal over several steps.
10. **What is tool calling?** (A11)
    Key points: the LLM gets tool definitions (name, description, parameters) and recommends a tool call. The application executes the tool and returns the result, then the LLM uses it for the answer. This connects LLMs to live data and APIs.
11. **What is MCP?** (A12)
    Key points: the Model Context Protocol, an open standard from Anthropic (late 2024) that standardises how AI apps connect to tools and data. It is like "USB-C for AI". It uses a client-server design, and servers expose tools, resources and prompts.
12. **What is prompt injection?** (S19)
    Key points: input crafted to override the system's instructions. It is ranked #1 in the OWASP LLM top 10. It can be direct, or indirect through poisoned documents or web pages.
13. **What is a benchmark?** (S20)
    Key points: a standardised test of a model on a task with a metric (accuracy, recall, perplexity) and a score, used to compare models.
14. **What is synthetic data?** (S23)
    Key points: artificially generated data that mimics the properties of real data. It is used when real data is scarce or sensitive, and it is cheap and well labelled.
15. **What is explainable AI?** (S22)
    Key points: methods that help humans understand how a model reached its output, to build trust and meet regulations. Examples: LIME, DeepLIFT, and decision-understanding dashboards.
16. **What is an agent skill?** (A15)
    Key points: a folder with a SKILL.md (YAML name and description, then markdown instructions, plus optional scripts, references and assets) that gives an agent procedural knowledge. It is an open standard.
17. **What is a reasoning model?** (A17, K)
    Key points: an LLM trained, mainly with RL, to "think" in a chain of thought before answering (plan, check, backtrack). It is more accurate on hard tasks but slower and more expensive.

## Level 2 — applied (how, why, compare)

18. **Explain the three stages of training a chatbot like ChatGPT.** (K)
    Key points: (1) **pre-training** on filtered internet text produces a base model, an "internet document simulator"; (2) **supervised fine-tuning** on conversations written by human labellers or synthetic ones produces an assistant; (3) **reinforcement learning** on practice problems with checkable answers lets it discover reasoning strategies, with **RLHF** (a reward model of human preferences) for unverifiable tasks.
19. **Why do LLMs hallucinate, and how can you reduce it?** (F5, K, F9)
    Key points: causes are training data quality and gaps, the generation or sampling method, unclear context, and imitating confident answers. Fixes: clear and specific prompts, lower temperature, few-shot examples, RAG or providing sources, tool use or web search, training models to say "I don't know", and human verification.
20. **Why is a bigger context window not always better?** (F4)
    Key points: compute grows quadratically (2× tokens → about 4× compute), information in the middle gets lost, and it creates a larger attack surface for jailbreaks or injection. Cost and latency also go up.
21. **How did transformers improve on earlier models like RNNs?** (F3)
    Key points: the attention mechanism relates every token to every other token to capture context, and it processes in parallel instead of sequentially, so training is faster and scales to large models.
22. **Compare RAG and fine-tuning for giving a model company knowledge.** (F9, A15)
    Key points: RAG retrieves at runtime, so it is easy to update with no retraining, cites sources and can say "I don't know", but it depends on good retrieval. Fine-tuning bakes knowledge or behaviour into the weights, which is expensive, must be redone when the model changes and gives no sources. Use RAG for changing facts.
23. **Explain the difference between prompt engineering and context engineering.** (F10)
    Key points: prompt engineering is wording the instruction (role, few-shot, chain-of-thought, constraints). Context engineering is assembling everything the model sees at the system level (memory, state, RAG, tool descriptions, dynamic prompts). Example: the "Paris, Kentucky" hotel.
24. **What are the similarities and differences between MCP and APIs?** (A12)
    Key points: both are client-server and abstract away internals. MCP is purpose-built for AI, offers dynamic runtime discovery and a standard interface for every server. APIs are general-purpose and each one is unique (REST: GET, POST, PUT, DELETE). MCP servers often wrap APIs, so they are layers rather than rivals.
25. **Name the four types of agent memory, with an example of each.** (A16)
    Key points: **working** (the context window, like RAM), **semantic** (facts and knowledge, e.g. CLAUDE.md, knowledge bases, vector DBs), **procedural** (how to do things, skills/SKILL.md), **episodic** (distilled past interactions). Not every agent needs all four.
26. **How does progressive disclosure work in agent skills, and why does it matter?** (A15)
    Key points: (1) only the name and description are loaded at startup, (2) the full SKILL.md is loaded when a request matches, (3) scripts and references are loaded only when needed. This saves context-window tokens even with hundreds of skills, so a clear description is crucial.
27. **What is the difference between a compound AI system and an AI agent?** (A13)
    Key points: both combine models with tools and data. In a compound system **a human programs the control logic** (a fixed path, e.g. RAG). In an agent **the LLM decides the path** (reason, act, observe, e.g. ReAct).
28. **Describe the ReAct loop.** (A13)
    Key points: Reason or plan, then Act (call a tool), then Observe the result, then decide whether to iterate or answer.
29. **How do vector databases differ from SQL databases, and why do they matter for AI?** (F8)
    Key points: they store embeddings and search by **similarity of meaning** rather than exact matches, and they handle unstructured data. They are flexible, scalable and fast. They power RAG, semantic search and recommendations.
30. **What are the strengths and weaknesses of LLM-as-a-judge?** (S21)
    Key points: there are two modes, direct assessment with a rubric and pairwise comparison. Strengths: scale, flexibility, nuance without a reference. Weaknesses: positional, verbosity and self-enhancement bias. Mitigation: swap positions and check verdicts.
31. **What are the limitations of benchmarks?** (S20)
    Key points: they can miss edge cases, models can overfit to them, and they saturate (finite lifespan). A high score doesn't guarantee performance on your own task.
32. **Direct vs indirect prompt injection: what's the difference, and how do you defend against them?** (S19)
    Key points: direct means the attacker types the prompt. Indirect means instructions are hidden in ingested data (RAG documents, web pages). It works because instructions and data are both just text. Defences: least privilege, human in the loop, input filters, curated data, RLHF, model scanning. There is no single fix.
33. **Why do LLMs struggle with spelling, counting or arithmetic?** (K, C)
    Key points: they see tokens, not characters, and each token gets limited computation. Fixes: spread reasoning over more tokens, or use code or a calculator tool.
34. **What are the layers of the AI stack?** (S18)
    Key points: infrastructure (GPUs, on-prem/cloud/local), models (open vs proprietary, size, specialisation), data (sources, pipelines, vector DB, RAG), orchestration (plan, tool calls, review, MCP), application (interfaces, integrations).
35. **Name the four machine properties from Anthropic's Capabilities and Limitations course and a typical failure of each.** (C)
    Key points: next-token prediction (plausible but unverified), knowledge (cutoff, gaps, hallucination), working memory (forgetting in long contexts), steerability (framing or bias, injection).

## Level 3 — advanced (business scenarios and trade-offs)

36. **A bank wants to automate refund decisions. Would you use a rules engine, an AI agent, or both? Explain.** (F6)
    Key points: a **hybrid**. Rules come first for clear-cut, structured cases (deterministic, auditable, cheap, testable). Escalate messy or unstructured cases (free text, photos, judgement) to an agent with tools. Add deterministic **guardrails** on the agent's output and a **human in the loop** above a value threshold.
37. **Your finance team wants a chatbot that answers questions about internal expense policies. Design it and name the risks.** (F9, F8, S19, F5)
    Key points: RAG over the policy documents (chunk, embed, store in a vector DB, retrieve, ground the answer, cite sources, say "I don't know"). Keep it up to date by updating documents rather than retraining. Risks: poor retrieval, hallucination, indirect prompt injection through documents, access control and data leakage. Evaluate with a test set or LLM-as-a-judge and keep human review.
38. **A CFO asks whether to use generative AI for the quarterly revenue forecast. What do you advise?** (S24, F6)
    Key points: probably not GenAI. Forecasting is well served by statistical or ML models at a fraction of the cost and with better explainability. Use the four considerations (needs, capabilities, integration, skills) and think about TCO and ROI. GenAI could help with narrative commentary on the forecast, not with producing the numbers.
39. **How would you choose between two LLMs for summarising customer complaints?** (S20, S21)
    Key points: public benchmarks are a starting point only. Build your own test set of real complaints, evaluate with a rubric (direct assessment) or pairwise comparison using an LLM judge plus human spot checks, and watch for judge biases. Also weigh cost, latency and data privacy (infrastructure).
40. **An invoice-processing agent sometimes approves invoices with mismatched amounts. How would you redesign it?** (A14, F6, S22)
    Key points: let the agent handle the happy path and **surface exceptions** (mismatches, missing data) to humans. Use deterministic validation rules and matching against records, guardrails and approval thresholds, least privilege, audit logs and explainability. Narrow the agent's scope.
41. **A bank wants to train a fraud-detection model but can't share customer data with the vendor. What options are there, and what are the risks?** (S23, S22)
    Key points: **synthetic data** that mimics real distributions (privacy, labelling, volume, reduced bias), generated with GANs or statistical methods. Risk: it misses real-world rare events or edge cases, so validate on real data internally. Add explainability (why a transaction is flagged), drift monitoring and a way for customers to challenge decisions.
42. **When would you pay for a reasoning model rather than a standard LLM in a business process?** (A17, K)
    Key points: use one for multi-step logic, complex analysis, debugging or tracing transactions, where accuracy is worth the extra cost and latency. Avoid it for simple, high-volume tasks like captions, routing or classification, where a smaller, cheaper model is better. Consider test-time compute budgets.
43. **You're connecting an agent to the company CRM, email and calendar. Would you use APIs directly or MCP? What security issues arise?** (A12, S19, A15)
    Key points: MCP gives standard integration and dynamic discovery, and is often a wrapper over the existing APIs. Security: least privilege per tool, human approval for actions like sending email, indirect prompt injection via emails or documents, vetting third-party MCP servers and skills (tool poisoning, malware).
44. **Explain why an AI assistant might give a confident wrong answer about a recent regulation, and how a user should respond.** (C, K, F5, F9)
    Key points: a knowledge limitation (training cutoff) plus next-token prediction (plausible text) plus no tool use. Fix: provide the regulation text or use RAG or web search with sources, ask it to cite, and verify (Discernment and Diligence).
45. **Design the memory and context for an AI assistant that helps an accounting team close the books each month.** (A16, A15, F10)
    Key points: **semantic** memory (chart of accounts, policies in AGENTS.md or a knowledge base), **procedural** memory (month-end close skills/SKILL.md with steps and scripts), **episodic** memory (distilled notes from last month's issues), **working** memory (the current context, summarised). Add tools or MCP for the ERP, human sign-off, and audit trails.
