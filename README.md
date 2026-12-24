# Dhruv Kumar Agrawal | AI & Backend Engineering

[View portfolio](https://dhruvkagrawal.github.io/) · [AI case studies](https://dhruvkagrawal.github.io/#cases) · [Backend projects](https://dhruvkagrawal.github.io/#work) · [Experience](https://dhruvkagrawal.github.io/#experience)

I build AI and backend systems for banking and healthcare. This repository hosts my portfolio website. The case studies explain how I evaluated retrieval quality, kept people in control of agent actions, and synchronized data across security tools.

## Selected work

| Project | Engineering approach | Result |
| --- | --- | --- |
| [Regulatory Q&A](https://github.com/Dhruvkagrawal/BFSI-RAG) | FastAPI and pgvector retrieve RBI and SEBI passages with page citations. An LLM reranks the results. | Top-1 retrieval improved from **84% to 95%** on 74 held-out questions from one RBI document. |
| [Vulnerability agent](https://dhruvkagrawal.github.io/#cases) | A LangGraph agent uses 8 tools and requires human approval for all 5 write actions. | Task success rose from **25% to 90%** with **zero unsafe writes** in a 40-task safety evaluation. |
| [Security integrations](https://dhruvkagrawal.github.io/#work) | Scheduled NestJS workers use RabbitMQ to synchronize records across 5 security tools. | **900,000+ records** synchronized. |

## Run the portfolio locally

Open [index.html](./index.html) in a browser. The site needs no build step.
