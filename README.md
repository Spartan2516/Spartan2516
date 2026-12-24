# Yash Patel

I build tools that help developers find and understand code in unfamiliar repositories. I am studying for a B.S. in Computer Science at Florida International University in Miami, where I work as a course assistant for Fundamentals of Software Testing.

**Open to Summer 2027 internships in software engineering, AI and machine learning.**

[Portfolio](https://www.yashpatel.me/) · [LinkedIn](https://linkedin.com/in/yashpatel2006) · [All repositories](https://github.com/Spartan2516?tab=repositories)

## Developer tools

### [OrderRift](https://github.com/Spartan2516/OrderRift)

Can an AI agent's tool calls give a different result just because they ran in a different order? I built a deterministic testing tool that runs a simulated workflow in every valid order, compares state, return values and external effects, and reduces any disagreement to two schedules that differ by one swap. It then suggests a missing dependency and verifies it by exploring again.

In its [largest bundled example](https://github.com/Spartan2516/OrderRift/blob/main/benchmarks/RESULTS.md), 184,800 of 277,200 valid orders disagreed with the baseline. After one added dependency, all 92,400 remaining orders agreed.

[Watch the demo](https://github.com/Spartan2516/OrderRift/blob/main/docs/images/demo.gif) · [How it works](https://github.com/Spartan2516/OrderRift/blob/main/docs/architecture.md) · [Linux, macOS and Windows tests](https://github.com/Spartan2516/OrderRift/actions/workflows/ci.yml)

### [SrcFold](https://github.com/Spartan2516/SrcFold)

Which files should a coding assistant read to fix a bug? I built a Python CLI that ranks files with BM25 and follows their imports. It explains each selection and exports the code as Markdown or JSON within a token budget. Everything runs locally.

In a [benchmark of 40 commits across eight repositories](https://github.com/Spartan2516/SrcFold/blob/main/benchmarks/HELDOUT.md), SrcFold found **59%** of changed files in its top five results on average, compared with **44.7%** for keyword counting.

[Watch the demo](https://github.com/Spartan2516/SrcFold/blob/main/docs/demo.gif) · [How ranking works](https://github.com/Spartan2516/SrcFold/blob/main/docs/how-it-works.md) · [Linux, macOS and Windows tests](https://github.com/Spartan2516/SrcFold/actions/workflows/ci.yml)

### [QuarryCode](https://github.com/Spartan2516/quarrycode)

Ask a question about a GitHub repository and follow the answer back to the exact files and lines. QuarryCode uses Tree-sitter to split source code, pgvector to retrieve relevant passages and FastAPI to stream answers to a Next.js interface.

[Code indexing](https://github.com/Spartan2516/quarrycode/tree/main/backend/app/services/ingestion) · [Retrieval code](https://github.com/Spartan2516/quarrycode/blob/main/backend/app/services/retrieval.py)

## Data and machine learning

### [Temvian](https://github.com/Spartan2516/Temvian)

Does a model score well only because its training data saw the future? I built a Python and DuckDB auditor that rebuilds what was known at each prediction time, traces leaked feature values to the source rows behind them and exports a corrected dataset.

In a [demo with 12,000 synthetic shipments](https://github.com/Spartan2516/Temvian#what-it-costs-a-model), a leaky model scored **0.92** ROC AUC offline but **0.67** when given only what was known at the time. A model trained on corrected features scored **0.71**.

[Explore the live report](https://spartan2516.github.io/Temvian/demo/) · [How it decides](https://github.com/Spartan2516/Temvian/blob/main/docs/semantics.md) · [Linux, macOS and Windows tests](https://github.com/Spartan2516/Temvian/actions/workflows/ci.yml)

## Backend systems

### [SeatLatch](https://github.com/Spartan2516/SeatLatch)

What happens when 100 students try to register for the last seat in a course? I built a Java and Spring Boot API that uses PostgreSQL transactions, row locks and idempotency keys to give the seat to exactly one of them, even across two application instances.

In a [benchmark of 30 rounds](https://github.com/Spartan2516/SeatLatch#results), a version without locking double-booked the seat in **29** rounds. SeatLatch did so in **0**.

[How it works](https://github.com/Spartan2516/SeatLatch/blob/main/docs/DESIGN.md) · [Benchmark report](https://github.com/Spartan2516/SeatLatch/blob/main/docs/images/report.png) · [Linux, Windows and Docker tests](https://github.com/Spartan2516/SeatLatch/actions/workflows/ci.yml)

## Accessible apps

### [Tivorla](https://github.com/Spartan2516/tivorla)

Which button makes the TV work? I built a free web app that turns a photo of an everyday device into step-by-step instructions, with the right button lit up at each step. It works offline, needs no account and never uploads photos. Optional text recognition runs on the device in a Web Worker and suggests button names for people to check.

Browser tests cover offline use, keyboard control, accessibility rules and the rule that no request leaves the site.

[Open the app](https://spartan2516.github.io/tivorla/) · [How it works](https://github.com/Spartan2516/tivorla/blob/main/docs/ARCHITECTURE.md) · [Text recognition results](https://github.com/Spartan2516/tivorla/blob/main/docs/OCR_RESULTS.md)

## Other projects

| Project | What I built | Stack |
| --- | --- | --- |
| [Zuuke](https://zuuke.shop) | I co-founded Zuuke to help people choose compatible PC parts for their budget and use case. | TypeScript, Next.js, Supabase, Claude |
| [Girgres](https://github.com/Spartan2516/girgres-website) | A product catalog with regional collections and a contact form that routes inquiries to the business. | Next.js, TypeScript, Resend |
| [AI Resume Analyzer](https://github.com/Spartan2516/ai-resume-analyzer) | A Python CLI that compares resumes with job descriptions using word counts and cosine similarity. | Python, scikit-learn |

## Technical skills

- **Languages** · Python, TypeScript, JavaScript, Java, SQL
- **AI and search** · Retrieval-augmented generation (RAG), embeddings, vector search, BM25
- **Web and data** · FastAPI, REST APIs, PostgreSQL, SQLAlchemy, Supabase, React, Next.js, Tailwind CSS
- **Testing and delivery** · pytest, Git, GitHub Actions, Vercel
