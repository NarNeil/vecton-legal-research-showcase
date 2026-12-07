# AI Legal Research Assistant for Vecton AI

**A retrieval-augmented (RAG) research assistant that answers questions about NSW law using the actual legislation and case law, with every citation checked before it is shown.**

Built for **Vecton AI**, a legal-tech startup, by a 9-person student team in the University of Sydney's SOFT3888 industry capstone (2026). We worked in weekly sprints with weekly client meetings and live client demos, and the client's feedback shaped each sprint.

> **Code available on request.** This was a client project, so the source lives in a private university repository. This page describes the product, how it works and what I built. I'm happy to walk through the code in an interview.

---

## Demo

<!-- Add screenshots or a short screen recording here, e.g.:
![Chat with verified citations](docs/chat.png)
![Fact-pattern matching results](docs/fact-pattern.png)
-->

*Screenshots coming soon.*

---

## The problem

Lawyers researching a question, for example "Is a supermarket liable when a customer slips on a spill?", have to find the relevant sections of an Act and then dig through thousands of judgments that apply them. General-purpose chatbots are risky here because they can invent cases and pinpoint citations.

## What it does

- **Ask questions in plain English** and get answers grounded only in retrieved extracts of the Act and NSW judgments. The model never answers from memory, and nothing is fine-tuned.
- **Verified inline citations:** every citation is resolved against the database before it becomes a link. It opens the exact section or judgment paragraph, and anything that can't be verified is shown as plain text instead of a link.
- **Follow-up questions work:** a question like "what if it was an employee?" is rewritten into a standalone question using earlier turns before search runs.
- **Fact-pattern matching:** upload a case document (PDF, DOCX or TXT) and get similar NSW judgments, ranked and linked to the matching paragraphs.
- **Search, case summaries and Word export:** filter by court, date or provision, get structured case summaries, and export selected sources to a `.docx` research memo.
- **Deployed:** packaged with Docker and deployed to Google Cloud Run.

## How it works

```mermaid
flowchart LR
    A[Open Australian Legal Corpus<br/>232,560 records] --> B[Ingestion pipeline<br/>filter, dedupe, parse]
    B --> C[(SQLite<br/>sections, paragraphs,<br/>full-text search)]
    B --> D[(ChromaDB<br/>bge-base embeddings)]
    Q[User question] --> E[LangGraph:<br/>condense → retrieve → generate]
    C --> E
    D --> E
    E --> F[Citation verifier]
    F --> G[Streamlit UI]
```

- **Retrieval:** combines vector search (ChromaDB) and keyword search (SQLite FTS5 / BM25) with reciprocal rank fusion. Score cutoffs let the system say "no relevant sources" instead of guessing.
- **Generation:** a LangGraph pipeline with pluggable LLMs (Gemini, OpenRouter or local Ollama). The model only sees numbered source IDs, never raw URLs, so it can't make up a link.
- **Data:** for the Civil Liability Act 2002 (NSW), the pipeline produced **213 Act sections**, **2,386 judgments** (NSW Supreme Court, Court of Appeal and District Court) and **18,802 parsed judgment paragraphs**. Adding another Act is a single config entry.

## What I built

- **Fact-pattern matching, end to end.** I built the upload interface, the retrieval service and the evaluation. Uploaded documents are split into token windows that fit the embedding model's limit, matched against judgment paragraphs, then grouped and ranked by unique case. Every displayed paragraph and link is re-verified before it's shown. Uploads are handled in memory in disposable worker processes and automatically deleted. The evaluation tracks case hit rate, recall, MRR, unsupported-query abstention and citation-hallucination rate.
- **Legal document parsing.** I wrote the parsers that turn raw legislation into a section hierarchy and pull court, date and citation metadata out of judgment headers. Everything else in the system builds on this data.
- **Search and source navigation.** I built the search page (plain-English query to ranked Act sections and judgment paragraphs), the section detail page showing the cases that apply each section, and the in-app judgment viewer that opens at the exact paragraph.
- **Multi-chat history:** the sidebar for saving and reopening research conversations.
- **Client liaison:** I was the team's main contact with Vecton for two sprints, including a live client demo, and turned the client's feedback into sprint priorities.

## Tech stack

Python · LangChain · LangGraph · ChromaDB · SQLite (FTS5) · Hugging Face (`BAAI/bge-base-en-v1.5`) · Gemini / OpenRouter / Ollama · Streamlit · pytest · Docker · Google Cloud Run

## What I learned

- **In legal AI, being right about sources matters more than sounding fluent.** Most of our engineering went into making sure the system could never show a source it hadn't verified.
- **Evaluate retrieval before tuning prompts.** Comparing vector, keyword and hybrid retrieval on labelled queries gave us clear numbers to decide between them.
- **Shipping to a real client every week changes priorities.** Each demo showed us which features mattered most to the client, so we could focus on those.

---

*A research aid, not legal advice. Built with the University of Sydney SOFT3888 team for Vecton AI.*
