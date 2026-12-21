# 02 — Agents and integration: tool calling, MCP vs APIs, agents, workflows, skills, memory, reasoning models

Study notes written from the IBM Technology video transcripts (paraphrased, not verbatim).

---

## 11. Tool calling
Source: *What is Tool Calling? Connecting LLMs to Your Data* (IBM)

- Tool calling makes an LLM aware of **real-time data** (databases, APIs, code execution) it wasn't trained on.
- **Traditional tool calling** flow:
  1. The client app sends **messages + a list of tool definitions** to the LLM.
  2. The LLM **recommends a tool call** (which tool, with what arguments) — it does **not** run the tool itself.
  3. The **client app executes** the tool (e.g. calls a weather API) and sends the result back.
  4. The LLM interprets the result and either asks for another tool or gives the **final answer** ("It's 71°F in Miami").
- A **tool definition** contains: the tool's **name**, a **description** (what it does / when to use it), and its **input parameters**.
- Tools can be APIs, databases, or code run in a code interpreter.
- Downside: the LLM may **hallucinate** or produce **incorrect tool calls**.
- **Embedded tool calling**: a **library/framework** sits between the app and the LLM, holds the tool definitions, **executes the calls itself** and **retries** if needed → fewer bad calls, final answer returned to the app.

Likely probes: who actually executes a tool (the app/library, not the model); what's in a tool definition; why tool calling reduces hallucination about live data.

---

## 12. MCP vs APIs
Source: *MCP vs API: Simplifying AI Agent Integration with External Data* (IBM, Martin Keen)

- **MCP (Model Context Protocol)**: an **open standard introduced by Anthropic in late 2024** that standardises how applications give **context and tools** to LLMs. Metaphor: a **USB-C port for AI apps** — any peripheral works through one standard.
- Architecture: an **MCP host** runs **MCP clients**; each client opens a **JSON-RPC 2.0** session to an **MCP server** (client–server). Servers expose capabilities (a database, a code repo, email…).
- Two needs MCP addresses for agents: **provide contextual data** and **enable tool use**.
- Server **primitives**:
  - **Tools** — actions/functions the AI can call (get_weather, create_event); server lists name, description, input/output schema, and executes the function.
  - **Resources** — **read-only** data the client can fetch (files, DB schema).
  - **Prompt templates** — predefined suggested prompts.
- **Dynamic discovery**: agents ask a server at runtime "what can you do?" (tools/list, resources/list, prompts/list) and use new capabilities **without redeploying code**.
- **API** = a set of rules for requesting another system's data or services; an **abstraction layer** (client doesn't need the server's internals). E.g. an e-commerce site using a payment API.
  - **REST** is the web default: HTTP methods **GET** (read), **POST** (create), **PUT** (update), **DELETE** (remove); endpoints like `GET /books/123`; responses usually **JSON**. Many commercial LLMs are themselves offered via REST.
- **Similarities**: both client–server, both abstract away internals, both simplify integration.
- **Differences**:
  - **Purpose**: MCP is **purpose-built for LLM/agents**; APIs are **general-purpose**.
  - **Discovery**: MCP supports **runtime dynamic discovery**; REST APIs usually don't — if they change, a developer must update the client.
  - **Standardised interface**: every MCP server speaks the same protocol ("build once, integrate many"); each API has unique endpoints, parameters and authentication (five APIs might need five adapters).
- **Not rivals — layers**: many MCP servers are **wrappers around existing APIs** (e.g. GitHub's MCP server translates tool calls into GitHub REST requests).

Likely probes: what MCP is and who introduced it; the USB-C analogy; three MCP primitives; one similarity and two differences vs APIs; why "layers, not adversaries".

---

## 13. AI agents
Source: *What are AI Agents?* (IBM, Maya Murad)

- Shift from **monolithic models** → **compound AI systems**. Models alone are limited to their training data and expensive to adapt (tuning needs data and resources).
- Example: "How many vacation days do I have?" — a model alone can't know. A **system** that lets the model create a search query against the HR database, fetch the result, then phrase the answer gets it right.
- Compound AI systems are **modular**: models (tuned, LLMs, image models) + programmatic components (output verifiers, query decomposition, database search, tools). Faster and easier to adapt than retraining a model. **RAG** is a common compound AI system.
- **Control logic** = the path a program follows to answer. In most compound systems a **human programs** it (so a RAG HR bot fails on a weather question). **AI agents put an LLM in charge of the control logic** — possible because LLM reasoning has improved.
- "Think fast" (act as programmed) vs "think slow" (plan, act, check, re-plan).
- Three agent capabilities:
  1. **Reason** — plan and reason through each step.
  2. **Act** — via **tools** (web/database search, calculator, code, another model, APIs).
  3. **Access memory** — inner reasoning logs and conversation history → personalisation.
- **ReAct** (Reason + Act): plan → act (call a tool) → **observe** the result → iterate until a final answer. Sunscreen example: vacation days (memory) + sun hours (weather forecast) + dosage (health website) + maths (calculator).
- **Sliding scale of autonomy**: for **narrow, well-defined** problems a **programmatic** approach is more efficient (agents may loop unnecessarily); for **complex, varied** tasks (e.g. solving GitHub issues) an **agentic** approach avoids configuring every path. **Human in the loop** in most cases for now.

Likely probes: compound AI system vs single model; what makes something an *agent* (LLM controls the logic); reason/act/memory; ReAct loop; when NOT to use an agent.

---

## 14. Building agents for real business workflows
Source: *Building AI Agents for Real-World Problems & Workflows* (IBM)

- Demos are easy; production is hard because real problems **span multiple systems**, involve **policies, approvals and rules**, must **fit existing workflows**, and need a **human in the loop**.
- Successful agents act as a **coordination layer**: maintain context, orchestrate actions across systems, enforce rules, decide when to hand control to a human.
- Four recurring patterns:
  1. **Multi-system orchestration** — e.g. **employee onboarding**: provision access, order equipment, schedule activities, assign and track training, using signals like role, location, start date. "The hard part isn't reasoning, it's reliable orchestration."
  2. **Policy-governed action execution** — e.g. **IT support**: interpret intent, check policies, auto-execute low-risk actions (password reset), escalate ambiguous/high-risk ones. Explicit control boundaries.
  3. **Exception handling in defined processes** — e.g. **invoice processing / order management**: extract data, match to records, validate against rules, route approval, update downstream systems. Value = handle the happy path consistently and **surface only exceptions** (missing/mismatched data) to humans.
  4. **Triage and routing at scale** — e.g. **customer service**: categorise, route to the right team, suggest responses from history; humans still resolve.
- Common traits of successful agents: **narrowly scoped**, orchestrate across systems, apply rules, keep **humans in the loop**, designed for **integration not isolation**. Value comes from alignment with workflows, limits and controls — not flashy autonomy.

Likely probes: name a business workflow suited to an agent and why; why agents fail in production; role of human-in-the-loop; invoice exceptions example (relevant to finance/accounting).

---

## 15. Agent skills
Source: *What AI Agent Skills Are and How They Work* (IBM, Martin Keen)

- LLMs know lots of **facts** but lack **procedural knowledge** — how *your* organisation does a task (e.g. a 47-step compliant financial report). Without a skill you must prompt every step every time, or the agent guesses.
- A **skill** = a folder with a **SKILL.md** markdown file:
  - **YAML front matter** with two mandatory fields: **name** and **description**. The description is the **trigger condition** (tells the agent when to use the skill). Optional: author, version.
  - **Body**: plain-markdown instructions — step-by-step workflow, rules, input/output examples.
  - Optional folders: **scripts/** (executable Python/JS/bash), **references/** (extra docs loaded if needed), **assets/** (templates, data files).
- **Progressive disclosure** (three tiers) keeps the context window small:
  1. At startup, only **name + description** of every skill (a few tokens each — a table of contents).
  2. When a request matches the description (decided by the LLM's own reasoning), load the **full SKILL.md body**.
  3. Load **scripts/references/assets** only when a step needs them.
- Comparison of knowledge sources:
  - **MCP** → tool access: what the agent can **reach** (not when/how to use it).
  - **RAG** → **factual** reference knowledge at runtime (doesn't teach *how*).
  - **Fine-tuning** → knowledge baked into **weights**; permanent but **expensive**, redo when the model changes.
  - **Skills** → **procedural** knowledge: how, in what order, with what judgement. Just files → version-controlled, easy to update, **portable**.
  - Skills often *use* MCP: MCP gives the capability, the skill gives the judgement.
- **Open standard** (agentskills.io, Apache 2.0), adopted by Claude Code, OpenAI Codex and others → a skill works on any platform supporting the spec.
- Cognitive-science mapping: **semantic** memory (facts) ↔ RAG/knowledge bases; **episodic** (experiences) ↔ conversation logs; **procedural** (skills) ↔ skill files.
- **Security**: skills can run scripts with file-system and API-key access; audits found public skills containing **prompt injection, tool poisoning, hidden malware** → review skills like any software dependency.

Likely probes: what a skill is; the two required fields; progressive disclosure and why it matters; skills vs RAG vs MCP vs fine-tuning; security risk.

---

## 16. The four types of agent memory
Source: *The Four Types of Memory Every AI Agent Needs* (IBM, Martin Keen)

- Human analogy: short-term memory, factual knowledge, learned skills, personal experience.
- **CoALA** framework (*Cognitive Architectures for Language Agents*, Princeton) — four memory types:
  1. **Working memory** = the **context window**: current conversation, system instructions, loaded files. Like **RAM** — fast but **volatile** (gone when the session ends) and **limited**; overfilling degrades performance (lost in the middle). Every chatbot has this.
  2. **Semantic memory** = **knowledge base**: facts, rules, conventions. In research: vector DBs or knowledge graphs; in practice often just **markdown files** — e.g. Claude Code's **CLAUDE.md** in the project root (architecture, conventions, build commands, what not to do), loaded **at the start of every session**. Without it the agent repeats mistakes.
  3. **Procedural memory** = **how to do things** → **agent skills / SKILL.md**, loaded via progressive disclosure (unlike semantic memory, which is always in context).
  4. **Episodic memory** = record of **past interactions and lessons**. Naive: save all transcripts. Better: **distilled notes** of what's worth remembering ("last time the auth bug was in the middleware"). Looks like learning, but **hardest to get right** — what to forget, when info is obsolete. Forgetting is an engineering problem.
- Not every agent needs all four: a **reflex agent** (thermostat, router) → working memory only; a **password-reset support agent** → working + procedural; a **coding agent** → all four.
- Memory is what separates a **chatbot** (one-off response) from an **agent** (responses shaped by persistent knowledge and experience).

Likely probes: name the four types with an example each; which one is the context window; where CLAUDE.md/AGENTS.md and SKILL.md fit; why episodic memory is hard.
(Practical link: in this very project, AGENTS.md = semantic memory, SKILL.md = procedural memory, the chat = working memory.)

---

## 17. Large reasoning models (LRMs)
Source: *What Are Large Reasoning Models?* (IBM, Martin Keen)

- **LLMs** predict the next token by statistical pattern matching ("reflex"). **LRMs** "**think before they talk**": plan, weigh options, double-check (e.g. in a sandbox) before answering.
- Reflex is fine for a fun social post; reasoning helps for debugging a stack trace or tracing cash flow through shell companies.
- **How they're built**:
  1. Start from a **pre-trained LLM** (broad language and knowledge).
  2. **Reasoning-focused fine-tuning** on curated logic puzzles, multi-step maths and coding tasks, each with a **chain-of-thought answer key** (plan → steps → solution).
  3. **Reinforcement learning**: rewards from **humans (RLHF)** or from **process reward models** that judge each reasoning step as good/bad.
  4. Optional **distillation**: a large **teacher** model generates reasoning traces used to train a smaller/newer model.
- **Inference-time (test-time) compute**: how much thinking a question gets at runtime. Harder questions get more budget; the model may run several chains of thought and **vote**, **backtrack** via tree search, or call tools (calculator, database, code sandbox).
- Trade-off: more compute → **higher cost and latency**, hopefully **higher accuracy**. Whether it's worth it depends on the problem.
- Pros: complex multi-step reasoning, better decisions (internal verification), **less prompt engineering** needed ("think step by step" is built in).
- Cons: higher compute cost (VRAM, energy, cloud bill), slower replies. A regular or smaller model may be better for simple tasks.
- Today's top benchmark scorers tend to be reasoning models.

Likely probes: LLM vs LRM; how reasoning is trained (CoT data + RL); what test-time compute means; when a business should *not* pay for a reasoning model.
