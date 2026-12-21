# 04 — Anthropic Academy: *AI Capabilities and Limitations*

> The lesson pages need an Anthropic Academy / Coursera login. These notes follow the course's **public outline** (module titles and stated learning objectives) and fill each module with the matching concepts from the other course sources (Karpathy and the IBM videos). **Add your own lesson notes under each heading**: the simulator will use them.

## What the course is
- It is an introductory course that gives a **working mental model of how generative AI behaves and why**.
- It is the companion to Anthropic's **AI Fluency 4D Framework**. That course teaches the *human* competencies (**Delegation, Description, Discernment, Diligence**), and this one teaches the *machine properties* those competencies respond to.
- **Learning objectives**: after the course you should be able to (1) recognise **what kind of "unexpected"** an AI output is, (2) place a task roughly on a **capability-to-limitation continuum**, and (3) respond with a **targeted fix**.

## Course outline
1. Intro: **What we mean by AI** and **How AI gets its character**
2. **Next-token prediction**
3. **Knowledge**
4. **Working memory**
5. **Steerability**
6. Putting it together: **When properties collide**
7. Course quiz

---

## What we mean by AI / How AI gets its character
- In this course "AI" means modern **generative AI / LLM-based assistants** like Claude. It doesn't mean every kind of AI (compare the IBM AI ⊃ ML ⊃ DL ⊃ GenAI picture).
- An assistant's **character** (helpful, honest, careful, its tone) is **not programmed line by line**. It comes from **training**: pre-training gives broad knowledge, then post-training (SFT on example conversations, RL / RLHF, and at Anthropic also Constitution-guided training) shapes how it behaves. A **system prompt** adds deployment-specific instructions.
- So when it behaves unexpectedly, the cause is a learned tendency, not a coding bug.

## Property 1 — Next-token prediction
- **Capability**: fluent, well-formed text in any style. It generalises patterns to new situations.
- **Limitation**: it produces what is **plausible**, not what is verified to be true. Output is **sampled**, so it can vary between runs (probabilistic, not deterministic). Each token gets limited computation ("models need tokens to think"). It sees tokens, not letters, so spelling and counting tasks are hard.
- **What the unexpected looks like**: a confident, plausible-sounding but wrong answer; different answers to the same question; arithmetic or letter-counting slips.
- **Targeted fixes**: ask for step-by-step reasoning or use a reasoning model; have it **use a tool or code** for maths and counting; run it several times or verify; use deterministic rules for decisions that must be repeatable.

## Property 2 — Knowledge
- **Capability**: broad general knowledge compressed into its parameters from training data.
- **Limitations**: there is a **training cutoff**, so it doesn't know recent events. It has **no access to your private data** unless you provide it. Its knowledge is a **vague recollection** that is weaker on rare topics. It may **hallucinate** to fill gaps instead of saying "I don't know".
- **What the unexpected looks like**: outdated facts, invented details or citations, or confident answers about niche topics.
- **Targeted fixes**: **provide the source** in the prompt, or use **RAG** or web search; ask it to cite sources and to say when it is unsure; verify high-stakes facts yourself (Discernment).

## Property 3 — Working memory
- **Capability**: it uses everything in the **context window**: the conversation, attached documents, the system prompt. Information in context is used far more reliably than information "remembered" from training.
- **Limitations**: the window is **finite**. Long conversations can push early details out, and details **buried in the middle** of long inputs get less attention. There is **no memory between separate chats** unless the product adds one (memory files, CLAUDE.md, skills).
- **What the unexpected looks like**: it forgets an instruction you gave earlier, contradicts something from the start of a long chat, or misses a detail in a long document.
- **Targeted fixes**: put key information in context (paste it, restate it), **start a fresh chat** with a summary, put important instructions at the start or end, break long tasks into parts, and use persistent context files.

## Property 4 — Steerability
- **Capability**: the output responds strongly to **how you ask**. Role, examples, constraints, format and tone instructions all shift it (prompt and context engineering; the 4D "Description" competency).
- **Limitations**: steering is **not absolute**. Vague prompts get generic answers, the wording or framing can **bias** the answer (leading questions; sycophancy, meaning agreeing with the user), and malicious input can steer it too (**prompt injection**). Trained values and safety behaviour are not overridden by a prompt.
- **What the unexpected looks like**: an answer that follows your framing instead of the facts, ignores a format request, or changes its position when you push back.
- **Targeted fixes**: give clear and specific instructions with examples (few-shot), state the audience and format, ask neutral rather than leading questions, ask for counter-arguments, and keep untrusted content clearly separated from instructions.

## When properties collide
- Real failures often combine properties. For example, a long chat (working memory) on a niche topic (knowledge) with a leading question (steerability) gives a fluent but wrong answer (next-token prediction).
- Diagnose by asking: *Is it fluent but unverified? Missing or outdated knowledge? Lost context? Steered by my framing?* Then apply the fix for that property.
- The **capability-to-limitation continuum** runs from tasks that sit well within its strengths (drafting, summarising text you provide, brainstorming, explaining concepts) to tasks that hit its limits (exact counts, recent facts, long precise computation, private data it doesn't have, decisions that need audited and repeatable logic).

Likely probes: name the four properties with an example failure and a fix for each; how AI gets its character; the 4D Framework link; diagnose an unexpected output.
