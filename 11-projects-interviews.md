# 11 · Projects, Interviews and a Study Plan

## Build real projects
Every project should include its problem statement, architecture, data source/license, setup instructions, tests, demo, evaluation, current limitations and what you personally contributed. Prefer a small working project to a large copied repository.

| Project | Skills | Completion criteria |
| --- | --- | --- |
| Expense tracker CLI | Python, files, OOP, tests | Validates CSV input, calculates totals, handles errors |
| Library lending database | SQL, DBMS, modeling | Constraints, joins, window reports, transaction test |
| Task API | FastAPI, REST, SQL | Persistent CRUD, input validation, tests, documentation |
| Sales pipeline | Python, SQL, data engineering | Incremental load, deduplication, freshness tests, rerun |
| Digit classifier | TensorFlow, CNN, ML evaluation | Reproducible split, confusion matrix, documented limitations |
| Document Q&A | Retrieval, LLMs, APIs | Grounded citations, refusal when unsupported, evaluation set |
| End-to-end capstone | Git, all layers, production | Pipeline → validated storage → model → API → monitoring |

## 16-week suggested path
Study around two hours per day, adjusting to your actual schedule. Weeks 1–3 Python, OOP, Git and CS; 4–5 SQL and DBMS; 6–7 HTTP, API development and testing; 8–10 pipeline modeling, orchestration and data quality; 11–12 ML fundamentals; 13 deep learning; 14 applied AI; 15–16 deployment and capstone. Each week choose one measurable deliverable, spend most of the time practicing, and leave one short session for review.

## Interview preparation by stage
- Python: mutable vs immutable, generators, exceptions, OOP, complexity.
- OS: process/thread, deadlock, race condition, virtual memory.
- Git: working tree/index/commit, clone, fetch, pull, merge conflicts.
- SQL: keys, normalization, joins, group by, transactions, indexes and query plans.
- Backend: what an API is, why FastAPI, status codes, authentication/authorization, validation.
- Data engineering: ETL vs ELT, batch vs stream, partitioning, idempotence, data quality.
- ML: supervised vs unsupervised, overfitting, train/test split, leakage, metrics.
- Deep learning: convolution, activation, loss, backpropagation, transfer learning.
- Applied AI: retrieval vs fine-tuning, hallucination, evaluation, prompt injection.
- Deployment: what changes between training and serving? How do you monitor drift and failures?

Answer using **Definition → Example → Tradeoff**. For your project use **Purpose → Input → Process → Output → Personal contribution → Limitation**. Explain your actual involvement including AI assistance; never invent metrics or claim results you did not measure.

## Weekly check
- [ ] I ran my example and checked the result.
- [ ] I understand why the design works and where it fails.
- [ ] I made meaningful commits with no secrets.
- [ ] I can explain the concept in my own words without notes.
- [ ] I documented the next improvement.

## Contribute thoughtfully
Report inaccuracies using GitHub Issues. If proposing improvements, make focused pull requests, cite authoritative docs, write your own explanations and test code. Respect the license of anything you reference. Do not paste private data or copied course materials.

See [the main roadmap](README.md) to choose your next lesson.
