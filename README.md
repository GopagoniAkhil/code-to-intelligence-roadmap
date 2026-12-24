# Code to Intelligence Roadmap

**Learn to program, understand computer systems, build reliable data pipelines, and turn data into useful AI applications.**

A practical learning resource for students, freshers, and career switchers. Start with fundamentals, practice by writing code, and build a portfolio you can explain without memorizing answers.

## 🚀 Learning path

| Stage | Read | Build |
| --- | --- | --- |
| 1 · Programming | [Python and OOP](01-python-oop.md) | CSV expense tracker |
| 2 · Computer science | [OS, networking, DSA](02-cs-foundations.md) | Log analyzer |
| 3 · Version control | [Git and GitHub](03-git-github.md) | Feature branch and pull request |
| 4 · Databases | [SQL, DBMS, data modeling](04-sql-dbms.md) | Library database |
| 5 · Backend engineering | [HTTP, REST APIs and FastAPI](05-backend-apis.md) | Task REST API |
| 6 · Data engineering | [ETL/ELT, warehouses and pipelines](06-data-engineering.md) | Daily sales pipeline |
| 7 · AI and ML | [AI, statistics and machine learning](07-ai-machine-learning.md) | Demand classifier |
| 8 · Deep learning | [Neural networks, CNNs and TensorFlow](08-deep-learning.md) | Image classifier |
| 9 · Applied AI | [LLMs, RAG and agents](09-applied-ai.md) | Document Q&A |
| 10 · Production | [Testing, deployment and MLOps](10-production.md) | Monitored prediction service |
| 11 · Portfolio | [Projects, interview practice and study plan](11-projects-interviews.md) | End-to-end capstone |

## How to study

1. Read one section. Explain the concept aloud in simple English.
2. Type the example yourself; change one thing and predict what happens.
3. Complete the challenge without a tutorial; test results against the expected behavior.
4. Commit your work to your own Git repository, with a README and explanations of your decisions.
5. Only mark a topic complete if you can explain and demonstrate it.

### Setup

Use a supported Python version compatible with your chosen libraries, Git, an editor, and SQLite for early database exercises. For example:

```bash
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# Linux or macOS: source .venv/bin/activate
python -m pip install --upgrade pip
```

Install dependencies only as you reach each chapter. Never commit passwords, API keys, datasets with private information, or generated virtual environments.

## Choose a career direction

- **Data engineer:** Python → SQL/DBMS → Git → APIs → pipelines → cloud, orchestration and data quality.
- **Backend developer:** Python/OOP → OS/networking → SQL → FastAPI → tests and deployment.
- **AI/ML engineer:** Python → SQL → statistics → ML → neural networks → applied AI → model serving and monitoring.

This is a learning roadmap, not a promise of employment. Build working examples, measure outcomes honestly, and use official documentation as the source of truth.

## Progress checklist

- [ ] Python and OOP
- [ ] OS, networking, data structures
- [ ] Git/GitHub
- [ ] SQL and DBMS
- [ ] APIs and backend
- [ ] Data engineering
- [ ] Statistics and ML
- [ ] Deep learning
- [ ] Applied AI
- [ ] Deployment and monitoring
- [ ] Complete one end-to-end portfolio project

**Maintained by Gopagoni Akhil.** Original educational material prepared with AI assistance; examples are for learning, and methods should be verified against the linked official documentation. Suggestions and corrections are welcome.

## Validation for this first release

The Python, SQLite, FastAPI, scikit-learn, data-pipeline and retrieval examples were checked with local sample inputs; the Markdown chapter links were checked. TensorFlow-dependent examples were syntax-checked but not run in the validation environment. Try them in a supported TensorFlow environment and compare your own measured results. The examples are deliberately small teaching exercises rather than hardened production implementations.
