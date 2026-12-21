# AGENTS.md — AI Job Interview Simulator

This project is a **mock job interview simulator** for an entry-level business position that involves AI. It is also practice for an oral exam on the course *AI in Business* (SDU), where an examiner asks AI-generated questions about the course materials.

## What to do when the user wants an interview
If the user asks to **start, begin, run or practise an interview** (for example "start an interview", "interview me", "mock interview", "let's practise", "quiz me"):

1. Use the **`interview-simulator` skill**: `.claude/skills/interview-simulator/SKILL.md`. If your tool does not load skills automatically, read that file now and follow it exactly.
2. Do not start building or editing code. The interview itself is the task.

For any other request (editing notes, adding questions), behave as a normal assistant working on this repo.

## Project layout
| Path | What it is |
|------|------------|
| `knowledge/` | The **knowledge base**: study notes made from the course transcripts and materials. This is the only source of truth for questions and grading. |
| `knowledge/00-karpathy-deep-dive.md` | Karpathy, *Deep Dive into LLMs like ChatGPT* |
| `knowledge/01-foundations.md` | IBM videos: AI/ML/GenAI, LLMs, transformers, context windows, hallucinations, deterministic vs probabilistic, embeddings, vector DBs, RAG, prompt vs context engineering |
| `knowledge/02-agents-and-integration.md` | IBM videos: tool calling, MCP vs APIs, AI agents, business workflows, agent skills, memory, reasoning models |
| `knowledge/03-systems-safety-evaluation-business.md` | IBM videos: AI stack, prompt injection, benchmarks, LLM-as-a-judge, explainability, synthetic data, selecting use cases |
| `knowledge/04-anthropic-capabilities-limitations.md` | Anthropic Academy course, *AI Capabilities and Limitations* |
| `knowledge/question-bank.md` | 45 example questions (levels 1 to 3) with answer keys |
| `.claude/skills/interview-simulator/SKILL.md` | The interview procedure: timing, question progression, feedback format |
| `interview-transcripts/` | Saved transcripts of completed interviews |
| `scripts/fetch_transcripts.py` | Optional: downloads the raw YouTube transcripts into `transcripts/` |

## Rules for any agent working here
- Ground every question and every verdict in `knowledge/`. Never invent facts, numbers or sources.
- Keep the knowledge notes paraphrased. Don't paste long verbatim transcript passages into `knowledge/`.
- Write and talk in plain, clear English. The user is a business (finance and accounting) student, not a developer.
