# 05 · Backend Engineering, HTTP, REST and FastAPI

An API is an agreed interface that lets software communicate. An HTTP API exposes operations through requests and responses. A backend validates data, applies business rules, reads/writes databases and returns a useful response.

## Foundation
- A request has a method, URL, headers and sometimes a body. A response has status, headers and usually a body.
- GET reads; POST commonly creates; PUT replaces a resource; PATCH modifies part; DELETE removes. Respect the contract of your own API.
- Typical codes: 200 success, 201 created, 400 malformed request, 401 missing/invalid authentication, 403 not authorized, 404 missing, 422 invalid validated input, 429 rate limited, 500 server error.
- JSON is a serialized data format. REST is an architectural style emphasizing resources, a uniform interface and stateless requests; JSON over HTTP alone doesn't prove full REST compliance.
- Authentication proves identity; authorization checks what that identity may do.

## First FastAPI service
Install fastapi and uvicorn in an isolated Python environment.
```bash
python -m pip install fastapi uvicorn
```

Save as app.py:
```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field

app = FastAPI()
tasks = {}

class TaskIn(BaseModel):
    title: str = Field(min_length=1, max_length=120)

@app.get("/health")
def health():
    return {"status": "ok"}

@app.post("/tasks", status_code=201)
def create_task(task: TaskIn):
    task_id = max(tasks, default=0) + 1
    tasks[task_id] = task.title
    return {"id": task_id, "title": task.title}

@app.get("/tasks/{task_id}")
def get_task(task_id: int):
    if task_id not in tasks:
        raise HTTPException(status_code=404, detail="Task not found")
    return {"id": task_id, "title": tasks[task_id]}
```

```bash
python -m uvicorn app:app --reload
```
Open http://127.0.0.1:8000/docs locally. POST {"title":"Learn SQL"}, expect 201 with id 1, then GET /tasks/1. GET /tasks/999 returns 404. Empty titles fail validation. This in-memory demo loses data on restart and is not concurrency-safe. It is deliberately not production-ready.

## From demo to production
Use a relational database, transaction boundaries, migrations, typed schemas, service/repository layers and automated tests. Add pagination, rate limits, consistent error responses, authentication and ownership checks on each resource. Store credentials via secrets/environment variables, never in Git. CORS is a browser policy, not authentication. Set timeouts on external services; retry only safe operations or use idempotency keys. Use async where APIs actually support asynchronous I/O; CPU-heavy work needs another execution strategy.

Frontend frameworks such as React can call a backend with fetch. Start with a simple HTML form before adding frontend tooling.

## Challenges
Implement DELETE and PATCH, then SQLite persistence. Write HTTP tests for successful creation, invalid data, missing records, and attempts to access another user's task. Add a documented OpenAPI contract and show it in a short demo.

- [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/)
- [MDN HTTP methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)
- [SQLAlchemy tutorial](https://docs.sqlalchemy.org/en/20/tutorial/)
