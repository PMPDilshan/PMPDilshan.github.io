*Originally published on [pmpdilshan.github.io](https://pmpdilshan.github.io/rag-telecom-runbooks.html).*

Every operations team has the same problem: the answer exists, but it's buried in a 40-page SOP, an old email thread or a runbook nobody has opened since it was written. At 2 a.m., during an outage, nobody wants to search a shared drive.

**Retrieval-Augmented Generation (RAG)** is a good fit for this. Instead of asking a large language model to "know" your network, you let it **look up your own documents** and answer from them, with sources. Here's a practical design I use for an operations knowledge assistant.

## Why RAG, not a plain chatbot

A general LLM doesn't know your vendor commands, your escalation matrix or your change rules. Fine-tuning is expensive and goes out of date. RAG keeps the knowledge in documents you already maintain, so updating the assistant means updating a document.

## The architecture

1. **Ingest:** SOPs, runbooks, vendor guides, past incident reports (PDF, Word, wiki pages)
2. **Chunk:** split into sections of roughly 300–800 tokens, keeping headings with each chunk
3. **Embed:** turn each chunk into a vector with an embedding model
4. **Store:** save vectors plus metadata (document, section, version, date) in a vector database such as Chroma, FAISS or pgvector
5. **Retrieve:** embed the user's question and fetch the most similar chunks
6. **Generate:** send the question plus retrieved chunks to the LLM with strict instructions to answer **only from the provided context** and cite the sources
7. **Serve:** expose it through a small REST API (FastAPI) in Docker, with a chat front end

LangChain or LlamaIndex can wire most of this together, but the steps are simple enough to build directly too.

## Details that make or break it

**Chunking by structure.** Splitting a runbook every 500 characters cuts commands in half. Split on headings and steps instead, and keep the heading path ("Alarm X → Checks → Step 3") in the chunk text.

**Hybrid search.** Operations questions are full of exact terms: alarm codes, cell IDs, command names. Pure vector search can miss them. Combining keyword search (BM25) with vector search, then re-ranking, works much better.

**Metadata filters.** Filter by vendor, technology or document version so a ZTE question doesn't get a Huawei procedure.

**Always show sources.** Every answer should link the exact section it came from. Engineers trust what they can check.

**Say "I don't know".** If retrieval finds nothing relevant above a similarity threshold, the assistant should say so instead of guessing.

## Keep it safe

- **Read-only first.** The assistant explains procedures. It does not execute commands on live network elements.
- **Access control.** Respect document permissions; not everyone should see every runbook.
- **No sensitive data leakage.** Keep customer data and credentials out of the index, and prefer models and hosting that meet your organisation's data rules.
- **Human approval** for anything that turns into an action, following normal change control.

## How to measure it

Build a small test set: 50 real questions from engineers with the correct answer and source. Track:

- **Retrieval hit rate:** is the right section in the top 5 results?
- **Answer accuracy and citation correctness**, reviewed by an engineer
- **Time to answer** compared with searching manually

Improve chunking and retrieval first. Most RAG quality problems are retrieval problems, not model problems.

## Takeaway

A RAG assistant won't run your network, but it can make your team's own knowledge available in seconds, with sources, at any hour. Start with one well-maintained set of runbooks, measure retrieval quality, and expand from there.

---

*Pathum Dilshan is an Engineer – Network Planning & Optimization at Mobitel, Sri Lanka, and an MSc Data Science & AI student at the University of Moratuwa. He writes about telecom, data and AI. Connect on [LinkedIn](https://www.linkedin.com/in/pathum-dilshan/) or visit [pmpdilshan.github.io](https://pmpdilshan.github.io/).*
