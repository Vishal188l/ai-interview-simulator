# 01 — Foundations: AI, LLMs, transformers, context windows, hallucinations

Study notes written from the IBM Technology video transcripts (paraphrased, not verbatim).
Each section ends with the points an interviewer is most likely to probe.

---

## 1. AI, machine learning, deep learning and generative AI
Source: *AI, Machine Learning, Deep Learning and Generative AI Explained* (IBM, Jeff Crume)

- **AI** = using computers to simulate (or exceed) human intelligence: learning, inferring, reasoning. Early AI (1950s–80s) was research projects, languages like Lisp and Prolog, then **expert systems** (hand-written rules) in the 1980s–90s.
- **Machine learning (ML)** = a subset of AI where the machine *learns patterns from data* instead of being explicitly programmed. Strong at **prediction** and **spotting outliers/anomalies** (e.g. unusual user behaviour in cybersecurity). More training data → more confident predictions. Became mainstream in the 2010s.
- **Deep learning** = a subset of ML that uses **neural networks** with **many layers** ("deep"). Loosely modelled on the brain. Trade-off: because of all the layers, it can be hard to explain *why* a result was produced (link → explainability).
- **Generative AI** = a subset of deep learning built on **foundation models**; it *generates new content* (text, images, audio, video). LLMs are one kind of foundation model; audio/video models enable chatbots and also **deepfakes** (useful for e.g. restoring a voice, but open to abuse).
- Nesting (Venn diagram): **AI ⊃ ML ⊃ deep learning ⊃ generative AI / foundation models**.
- "Is generative AI really generative?" Analogy: every musical note already exists, yet new songs are still composed — recombination can create genuinely new content.
- Foundation models are what made AI adoption explode.

Likely probes: order the four terms; what makes deep learning "deep"; ML vs traditional rule-based programming; why deep learning is harder to explain.

---

## 2. How large language models work
Source: *How Large Language Models Work* (IBM, Martin Keen)

- An LLM is an instance of a **foundation model**: pre-trained on huge amounts of **unlabeled data, self-supervised**, so it learns generalisable patterns. LLMs apply this to text and text-like data (including code).
- "Large" refers to both data (potentially petabytes; 1 GB of text ≈ 178 million words) and **parameters** (values the model adjusts while learning; more parameters → more complex model). Example: GPT-3 — ~45 TB of training data, 175 billion parameters.
- **LLM = data + architecture + training.**
  - Architecture: a neural network; for GPT, a **transformer**, which considers each word in relation to every other word to understand context.
  - Training: learn to **predict the next word**. Starts random ("the sky is bug"), adjusts parameters to reduce the gap between prediction and actual text, until it reliably says "blue".
- **Fine-tuning**: further training on a smaller, task-specific dataset to make a general model expert at a specific task.
- Business uses: customer-service chatbots (free humans for complex cases), content creation (emails, posts, scripts), software development (generate and review code).

Likely probes: what "pre-trained" and "self-supervised" mean; what a parameter is; next-word prediction; pre-training vs fine-tuning; give a business application.

---

## 3. Transformers
Source: *What are Transformers?* (IBM)

- GPT = **Generative Pre-trained Transformer**. GPT-3 is an **autoregressive** model (generates one token at a time, each conditioned on what came before).
- A transformer **transforms one sequence into another** (e.g. English → French).
- Original design has an **encoder** (processes the input sequence, works out which parts relate to each other) and a **decoder** (uses those encodings to generate the output sequence).
- Translation isn't word-by-word lookup — word order and idioms differ, so context matters.
- Training described as **semi-supervised**: unsupervised pre-training on large unlabeled data, then supervised fine-tuning.
- Key difference from **recurrent neural networks (RNNs)**: RNNs process words strictly in order; transformers use an **attention mechanism** that looks at the context of every item in the sequence and can process in **parallel** → much faster training, which is why they scaled.
- Uses beyond translation: summarisation, writing documents, playing chess, image processing (rivalling convolutional neural nets).

Likely probes: what attention does; why transformers beat RNNs (parallelism); encoder vs decoder; what "autoregressive" means.

---

## 4. Context windows
Source: *What is a Context Window?* (IBM, Martin Keen)

- The context window is the model's **working memory**: how much of the conversation/input it can "see" when generating the next response.
- If a conversation becomes longer than the window, the earliest parts fall out; the model then guesses about what came earlier → can cause **hallucinations**.
- Measured in **tokens**. A token can be a character, part of a word, a whole word, or a short phrase. A **tokenizer** converts text to tokens; different tokenizers split text differently. Rule of thumb: 1 English word ≈ 1.5 tokens (100 words ≈ 150 tokens). Example: "amoral" → "a" + "moral" (two tokens); the "a" in "cat" is not its own token.
- Transformers use **self-attention**: computes how relevant each token is to every other token. Window size = max tokens the model can attend to at once.
- Sizes grew fast: early LLMs ~2,000 tokens; IBM Granite 3 has 128,000; others more.
- What fills a window: user prompts, model responses, the (often hidden) **system prompt**, attached documents and code, and **RAG** retrieved content.
- Challenges of long windows:
  1. **Compute** scales **quadratically** — double the tokens → ~4× the compute.
  2. **Performance**: models do best when relevant info is at the **beginning or end**; performance drops for info buried in the **middle** ("lost in the middle", 2023 paper).
  3. **Safety**: longer input = bigger attack surface; harmful instructions hidden deep in long input are harder to detect (jailbreaking).

Likely probes: define context window; what a token is; what happens when the conversation exceeds the window; why bigger isn't always better (quadratic compute, lost-in-the-middle, attack surface).

---

## 5. Hallucinations
Source: *Why Large Language Models Hallucinate* (IBM, Martin Keen)

- **Hallucination** = output that deviates from facts or contextual logic — plausible-sounding but wrong. Example: Google Bard's launch claim that the James Webb telescope took the first exoplanet image (actually 2004).
- Types (low → high granularity):
  - **Sentence contradiction** — contradicts an earlier sentence.
  - **Prompt contradiction** — contradicts the prompt (asked for a positive review, writes a negative one).
  - **Factual contradiction** — states a false fact.
  - **Nonsensical / irrelevant** — adds information that doesn't belong.
- Causes:
  - **Data quality** — training data contains noise, errors, biases; and doesn't cover every topic, so models generalise without verifying.
  - **Generation method** — decoding methods (beam search, sampling, etc.) trade off fluency vs diversity, accuracy vs novelty.
  - **Input context** — unclear, inconsistent or missing context (the "Can cats speak English?" / Garfield example).
  - Better reasoning tends to reduce hallucinations.
- Mitigation by users:
  - **Clear, specific prompts.**
  - **Active mitigation via settings**, e.g. **temperature**: low = focused, conservative; high = creative but more hallucination risk.
  - **Multi-shot (few-shot) prompting** — give several examples of the desired output.
- (Also linked elsewhere: RAG grounds answers in sources; context windows overflowing cause guessing.)

Likely probes: define hallucination; name a cause; how temperature affects it; how a business can reduce hallucination risk (prompts, RAG, human review).

---

## 6. Probabilistic vs deterministic: AI agents vs business rules
Source: *AI Agents vs Business Rules: Which Should Make Decisions?* (IBM)

- **Business rules engine**: logic a person wrote explicitly — *if* conditions *then* action (e.g. if order < 30 days AND not final sale → approve refund).
  - **Deterministic**: output is a fixed function of the input; same input → same answer.
  - Best when the decision is **well-defined** and inputs are **structured** (refund policy, loan eligibility, insurance pricing tiers).
  - Advantages: the rule *is* the explanation → great for **audits/regulated work**; each branch can be **unit-tested**; **no AI inference cost**; fast and cheap.
  - Weakness: only handles what was anticipated.
- **AI agent**: given a **goal, context and tools**, works out the steps itself. Built on an LLM that samples from a **probability distribution** → **probabilistic**: the same request can give different answers.
  - Best when the logic can't be written down in advance: **messy/unstructured input** (free text, photos), unanticipated cases, **judgement** (is "the dumbbells are too heavy" a valid return reason?). Can call tools (vision model, order history).
- **Hybrid is the usual answer**:
  1. Request → **rules engine first** (cheap, fast) → clear approve/decline.
  2. If rules can't decide → **escalate to an AI agent**.
  3. Agent's recommendation passes **deterministic guardrails** (e.g. above a value threshold).
  4. High stakes → **human in the loop** before the final decision.

Likely probes: define deterministic vs probabilistic; when you'd choose rules vs an agent for a business decision; why run rules first; role of guardrails and human-in-the-loop.

---

## 7. Word embeddings
Source: *What are Word Embeddings?* (IBM)

- Embeddings represent words as **numeric vectors** so that **similar meanings sit close together**; distance and direction encode similarity. Needed because ML algorithms can't process raw text — they need numbers.
- Toy example: "apple" and "orange" vectors are close; "happy" and "sad" point in opposite directions. Real embeddings have **hundreds of dimensions**.
- NLP uses: text classification (spam detection, topic categorisation), **named entity recognition** (people, places, organisations), word similarity/analogy (king : queen :: man : woman), Q&A, clustering, finding similar documents, recommendations.
- How they're created: train a model on a big corpus (e.g. Wikipedia); preprocess (tokenize, remove stopwords/punctuation); a sliding window picks target and context words; model learns to predict words from context; parameters adjusted to minimise prediction error.
- Two approaches:
  - **Frequency-based**, e.g. **TF-IDF** (term frequency–inverse document frequency): highlights words frequent in one document but rare across the corpus ("espresso" in a coffee article; "the" scores low).
  - **Prediction-based**: learn semantic relationships from context (e.g. "dog" ↔ bark, wag, tail). Models: **word2vec** (Google, 2013; **CBOW** predicts a word from its context, **skip-gram** predicts context from a word) and **GloVe** (Stanford, 2014; uses global co-occurrence statistics).
- **Contextual embeddings** (transformers): the same word gets a **different vector depending on context** — "bank" (money) vs "bank" (river). Traditional embeddings give one fixed vector per word.

Likely probes: what an embedding is and why we need it; how similarity is captured; static vs contextual embeddings; an example business use (search, recommendations).

---

## 8. Vector databases
Source: *What is a Vector Database?* (IBM)

- Evolution of databases: **SQL** (structured tables) → **NoSQL** (unstructured documents; web, big data) → **graph** (nodes and relationships) → **vector databases** (for AI applications).
- A **vector** is an array of numbers representing any complex object (text, images, documents, audio). **Embeddings** are these vectors stored in a multi-dimensional space so related items group together.
- Use cases: chatbots/NLP (understanding semantic relationships, e.g. car ~ engine), image/video/voice recognition, **similarity search** and **recommendation engines**.
- Benefits over forcing vectors into SQL/NoSQL:
  1. **Flexibility** — ingest any data type (docs, images, speech) with little preparation.
  2. **Scalability** — millions/billions of vectors.
  3. **Speed/performance** — indexed vectors, low-latency similarity queries.
- Architecture advice: be **polyglot** — use several database types side by side rather than relying on one.

Likely probes: what a vector DB stores; how it differs from a SQL database (search by similarity of meaning, not exact match); why it matters for RAG and recommendations.

---

## 9. Retrieval-augmented generation (RAG)
Source: *What is Retrieval-Augmented Generation?* (IBM, Marina Danilevsky)

- Two LLM problems shown by the "which planet has the most moons?" story: answers can be **out of date** and have **no source**. (Remembered answer: Jupiter; current answer from NASA at the time: Saturn, 146 moons.)
- RAG adds a **content store** (open like the internet, or closed like company documents/policies). Flow: user prompt → **retrieve** relevant content → **combine** with the question → **generate**.
- The augmented prompt has three parts: **instruction + retrieved content + user question**.
- Benefits:
  - **Up to date** without retraining — just update the data store.
  - **Grounded with sources/evidence** → less hallucination, less leaking of training data.
  - Model can say **"I don't know"** when the store has no answer.
- Risk: a **weak retriever** gives poor grounding, so answerable questions go unanswered. Work happens on both sides: better retrieval *and* better generation.
- (Link: vector databases and embeddings typically power the retrieval step; RAG content takes up context-window space.)

Likely probes: explain RAG in one sentence; RAG vs fine-tuning for keeping knowledge current; what can go wrong (bad retrieval); business example (policy assistant over company documents).

---

## 10. Prompt engineering vs context engineering
Source: *Context Engineering vs. Prompt Engineering* (IBM, Martin Keen — "Agent Graeme")

- **Prompt engineering** = crafting the input text: instructions, examples, formatting cues.
- **Context engineering** = the broader, **system-level** discipline of programmatically assembling **everything the model sees at inference**: prompts *plus* retrieved documents, memory, state, tools.
- Agent Graeme example: booked a hotel in Paris, *Kentucky* (missing context — could have used a calendar tool or looked up the conference), then a €900/night Ritz (missing context — the company travel policy).
- Prompt engineering techniques:
  - **Role assignment** ("You are a senior Python developer reviewing for security…").
  - **Few-shot examples** — show 2–3 input/output pairs ("show, don't tell").
  - **Chain-of-thought** ("think step by step") — popular before RL-trained reasoning models.
  - **Constraint setting** ("max 100 words", "only use the provided context").
- Context engineering components:
  - **Memory**: short-term (summarise long conversations to fit the window) and long-term (vector DB of preferences, past trips).
  - **State management**: where are we in a multi-step task (did the flight booking succeed?).
  - **RAG** with **hybrid search** (semantic + keyword), returning only relevant sections.
  - **Tools** with clear descriptions (what it does, when to use it, constraints).
  - **Dynamic prompts**: a static template filled at runtime — the final prompt may be ~80% dynamic content, ~20% static instructions.
- Summary: prompt engineering gives better questions; context engineering gives better systems.

Likely probes: define each; give a technique for each; why agents fail without good context; example from a business process.
