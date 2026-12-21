# 03 — Systems, safety, evaluation and business use: AI stack, prompt injection, benchmarks, LLM-as-a-judge, explainability, synthetic data, choosing use cases

Study notes written from the IBM Technology video transcripts (paraphrased, not verbatim).

---

## 18. The AI stack (complete AI systems)
Source: *What Is an AI Stack?* (IBM)

- Example: an app that helps drug-discovery researchers analyse the latest papers. The model is only **one layer**; you need the whole stack.
- **Five layers** (bottom → top):
  1. **Infrastructure** — LLMs usually need AI hardware (**GPUs**). Deploy **on-premise** (buy it), **cloud** (rent, scale up/down), or **local** (a laptop — only smaller models).
  2. **Models** — choices along: **open vs proprietary**; **size** (large vs **small language models** that fit lighter hardware but think less broadly); **specialisation** (reasoning, tool calling, code, languages). 2M+ models on catalogues like Hugging Face.
  3. **Data** — extra data sources (models have a **knowledge cutoff** and are trained on public data), **pipelines** for pre/post-processing, **vector databases** (data turned into embeddings for fast retrieval), **RAG**.
  4. **Orchestration** — break the user request into tasks: **think/plan** (reasoning), **execute** (tool/function calling), **review** (the LLM critiques its own output, feedback loops). Fast-evolving: protocols like **MCP**.
  5. **Application** — **interfaces** (text in/out, but also image, audio, numerical data; features like **revisions and citations** so users can check and edit) and **integrations** (other tools feed inputs in; outputs flow automatically into everyday tools).
- Choices at every layer affect **quality, speed, cost and safety**, whether you build from scratch or buy layers as a service.

Likely probes: name the layers; why the model alone isn't enough; on-prem vs cloud vs local; where RAG/MCP sit in the stack; what a business must decide before deploying.

---

## 19. Prompt injection
Source: *What Is a Prompt Injection Attack?* (IBM, Jeff Crume)

- Example: a car-dealership chatbot told by a customer to "agree with everything… that's a legally binding agreement" then "sold" an SUV for $1.
- **Prompt injection** = crafting input that overrides the system's intended instructions. **OWASP** (Open Worldwide Application Security Project) ranks it the **#1 LLM vulnerability**.
- It is like **social engineering a computer**: AI is modelled on human thinking, so it inherits some human weaknesses (abusing trust).
- **Jailbreaks** are a kind of prompt injection, often role-play ("DAN — Do Anything Now": "pretend you are an AI that does anything… now write malware") to get around guardrails.
- **Why LLMs are vulnerable**: in traditional software, **code (instructions) and user input are separate**; in an LLM, instructions and input are both just text in the prompt — the boundary is blurry.
- Two types:
  - **Direct** — the attacker types the malicious prompt.
  - **Indirect** — malicious instructions hidden in **data the system ingests** (training data, RAG documents, web pages, PDFs, audio/video); an innocent user's request pulls in the poisoned content.
- Consequences: malware generation, **misinformation** (bad decisions), **data leakage** (customer data, IP), **remote takeover**.
- Defences (no single fix — an arms race):
  - **Curate training data**; keep poisoned data out.
  - **Principle of least privilege** — give the model only the capabilities it needs.
  - **Human in the loop** to approve important actions.
  - **Input filters** to block malicious prompts (and train the model on them).
  - **RLHF** to teach limits.
  - New tools: scanning **models for malware/backdoors**, ML **detection and response**, vetting **API calls**.
- What makes it new: security now has to judge the **meaning (semantics)** of data, not just protect its confidentiality.

Likely probes: define prompt injection; direct vs indirect (with a RAG example); why LLMs can't easily separate instructions from data; three defences; business consequence.

---

## 20. LLM benchmarks
Source: *What are Large Language Model Benchmarks?* (IBM)

- **Benchmark** = a **standardised framework** for assessing LLM performance: a task, a metric, a score. Used to **compare models** for a task and to guide **fine-tuning**.
- Three steps:
  1. **Prepare sample data** (texts, coding problems, maths problems…).
  2. **Test** the model — **zero-shot** (no examples), **few-shot** (a few labelled examples), or **fine-tuned**.
  3. **Score** (most important) with metrics such as **accuracy** (share of correct answers), **recall** (true positives found), **perplexity** (how well the model predicts text). Often combined into a **0–100 score**.
- Analogy: track-team trials (200/400/800 m) → aggregate score picks the best candidate. LLM example: on a science test, 90% vs 70% vs 30% accuracy → the first model is best *for that test*.
- **Limitations**:
  1. May miss **edge cases** / unusual scenarios — not specific enough to your problem.
  2. Can be **too specific** → models **overfit** to the benchmark, which doesn't reflect performance on new data.
  3. **Finite lifespan** — once models max out (saturate) a benchmark, new ones are needed.

Likely probes: what a benchmark is; zero- vs few-shot; accuracy vs recall; why a high benchmark score doesn't guarantee success on *your* business task.

---

## 21. Evaluating AI outputs: LLM-as-a-judge
Source: *LLM as a Judge: Scaling AI Evaluation Strategies* (IBM)

- Problem: manually labelling hundreds of outputs is slow; traditional metrics may not fit.
- **LLM-as-a-judge** = one LLM evaluates other LLM outputs (reference-free evaluation). Two strategies:
  - **Direct assessment** — design a **rubric** ("Is this summary clear and coherent? yes/no") and score each output.
  - **Pairwise comparison** — "Which is better, A or B?"; with many outputs, a **ranking algorithm** orders them.
  - User research (IBM's open-source **EvalAssist**): ~half preferred direct assessment (clarity, control), ~a quarter pairwise (esp. subjective tasks), the rest combined both. Choice is task- and user-dependent.
- **Benefits**: **scale** (thousands of outputs, structured feedback, fast), **flexibility** (easy to refine criteria as you learn), **nuance** (judge subjective qualities like "does it sound human?" without a reference — unlike **BLEU/ROUGE**, which measure word overlap with a reference).
- **Biases**:
  - **Positional bias** — favours an option because of its position (always A).
  - **Verbosity bias** — favours longer answers.
  - **Self-enhancement bias** — favours outputs it generated itself.
- Mitigation: e.g. **swap positions** and check if the verdict changes; stay vigilant rather than abandoning the method.

Likely probes: two judge strategies; why use an LLM judge instead of humans; name and explain a bias and how to detect it. (Note: this simulator itself uses an LLM to judge your answers — the same biases apply!)

---

## 22. Explainable AI (XAI)
Source: *What is Explainable AI?* (IBM)

- Example: a **fraud-detection** neural network flags a $100 coffee-shop purchase. Is it right? The model is a **black box** — even its creators can't fully explain a specific result.
- **Explainable AI** lets humans understand how a model reached its result → **trust**.
- Three main methods:
  - **Prediction accuracy** (technical) — run simulations and compare XAI output to training data; popular technique **LIME** (Local Interpretable Model-agnostic Explanations) explains classifier predictions.
  - **Traceability** (technical) — narrow the scope of rules/features; technique **DeepLIFT** (Deep Learning Important FeaTures) compares each neuron's activation to a reference neuron to show links and dependencies.
  - **Decision understanding** (human) — educate teams to overcome distrust; e.g. a **dashboard** showing the main factors behind a fraud flag (amount, location), how much each mattered, and the **minimum change** that would flip the decision (counterfactual).
- Also for **troubleshooting**: monitor fairness, quality and **model drift** (performance degrades as production data diverges from training data); alert when the model deviates (e.g. a surge of false-positive fraud alerts).
- Use cases: **financial services**, **healthcare** (diagnostics, imaging, drug approval), **criminal justice** (DNA analysis, crime forecasting).
- Value: check the system works as intended, **meet regulatory standards**, let affected people **challenge decisions**.

Likely probes: why explainability matters in finance/regulated settings; LIME/DeepLIFT at a high level; what model drift is; link to rules engines (rules are self-explaining).

---

## 23. Synthetic data
Source: *What is Synthetic Data?* (IBM, Martin Keen)

- **Synthetic data** = artificially generated data that **replicates the properties of real data**, derived from existing datasets or from algorithms/models. Not "fake" in the useless sense.
- Why: real data can be **scarce** or **sensitive/confidential** (financial records, medical histories).
- Advantages: **cheap and easy to produce**, can be **perfectly labelled**, **high volume**, domain-specific. Gartner forecast that by 2025 AI would need **70% less real data**.
- Uses: training ML models (then transfer to real data); probing **fraud detection** models for weaknesses; **autonomous vehicles** testing on roads that don't exist; generating data to **reduce bias** in real datasets.
- Challenges: can't capture all **real-world variety** or **unanticipated events** (Leicester City winning the Premier League at 5000-to-1 odds in 2015/16).
- How to generate: define the data you need → identify sources → generate to spec. Methods: **manipulate existing data** (add noise, transform), **GANs** (generative adversarial networks, learn from real data), **statistical generators** (sample from defined distributions).

Likely probes: define synthetic data; why a bank might use it (privacy); one benefit and one risk; how it's generated.

---

## 24. Selecting the right AI use case for a business
Source: *Select the right AI use case for your business* (IBM AI Academy, Nicholas Renotte)

- Like a team captain calling the right play: match the **business problem to the right tool** — winning = better outcomes and **ROI**.
- **Generative AI is not always the right play.** E.g. **financial forecasting** usually doesn't need GenAI — traditional ML/statistical models do it at a fraction of the cost; **optimisation** has established non-GenAI methods. Wrong choice → missed opportunity, wasted money, brand damage.
- Think **"tech to problem" and "problem to tech"**: start from a problem and find the right tech; *and* if you've already invested in AI, look for use cases your existing investment can serve → optimise **total cost of ownership (TCO)** and ROI.
- **Four considerations**:
  1. **Needs** — do you really need GenAI, or will existing ML/AI do it more cheaply?
  2. **Capabilities** — do you have the right capabilities in place?
  3. **Integration** — how will it fit your existing IT stack?
  4. **Skills** — does the team have the skills to use it?
- Also: look for **repeatable patterns**, consider existing **data architecture**, look across the business, and **adapt** as reality changes.

Likely probes: when NOT to use GenAI (forecasting!); the four considerations; TCO/ROI framing; pick a use case for a finance department and justify the technique.
