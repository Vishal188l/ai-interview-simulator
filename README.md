# AI Job Interview Simulator (project version)

A mock interview that runs locally in an AI coding agent (Claude Code, or any agent that reads `AGENTS.md`). It tests your understanding of AI for an **entry-level business position involving AI** and gives you feedback at the end.

Course: *AI in Business 2026*, SDU Business School.

## How to use it
1. Download or clone this repository to your computer.
2. Open the folder in Claude Code (in the Terminal: `cd` into the folder, then run `claude`), or open it as a project in the Claude desktop app.
3. Type: **start an interview**

The interviewer then:
- asks **one question at a time** and waits for your answer,
- starts with **basic** questions and moves on to **applied** and **business-scenario** questions,
- lasts about **five minutes** (it checks the clock before each question),
- ends with **feedback**: a verdict for each question, your strengths, knowledge gaps, incorrect answers with the correct explanation, and what to review (file and section),
- saves the full transcript to `interview-transcripts/`.

## How it works
| File | Role |
|------|------|
| `AGENTS.md` | Project instructions. Tells the agent that "start an interview" means running the interview skill. (`CLAUDE.md` imports it for Claude Code.) |
| `.claude/skills/interview-simulator/SKILL.md` | The interview procedure: persona, timing, question progression, grading rules and feedback format. |
| `knowledge/` | The knowledge base: notes made from the course transcripts and materials, plus a question bank with answer keys. |
| `scripts/fetch_transcripts.py` | Optional. Downloads the raw video transcripts locally into `transcripts/`. They are not stored in the public repo. |

## Knowledge base sources
- Andrej Karpathy, *Deep Dive into LLMs like ChatGPT*
- Anthropic Academy, *AI Capabilities and Limitations*
- 24 IBM Technology videos: how LLMs work, AI/ML/GenAI, transformers, context windows, hallucinations, AI agents vs business rules, embeddings, vector databases, RAG, context vs prompt engineering, tool calling, MCP vs APIs, AI agents, agents for real-world workflows, agent skills, agent memory, reasoning models, the AI stack, prompt injection, benchmarks, LLM-as-a-judge, explainable AI, synthetic data, and selecting AI use cases.
