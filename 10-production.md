# 10 · Production, Testing, Deployment and MLOps

A working notebook is not the same as a reliable service. Production engineering turns a prototype into a maintainable system with measurable behavior.

## Learn in order
1. Unit tests for functions; integration tests for databases and API routes; end-to-end tests for critical workflows.
2. Reproducible environments: pin tested dependencies, isolate configuration, version training data appropriately and store artifacts safely.
3. Containers: images, containers, ports, environment variables, volumes, health endpoints; avoid root processes when practical.
4. Continuous integration: run lint/tests on pull requests. Continuous delivery: release verified artifacts with approvals and rollbacks.
5. Cloud fundamentals: compute, object storage, managed databases, networking, identity, budgets. Understand local deployment before cloud deployment.
6. Model serving: identical preprocessing at train and inference, input validation, batching, timeouts, model version, monitoring, rollback.
7. Advanced: drift detection, reference datasets, canary deployments, shadow evaluation, retraining criteria, observability, privacy and security.

## Minimal serving lab
Train a classifier locally in an isolated environment; save the trained trusted artifact; define the exact input schema and label mapping. For TensorFlow, load it once rather than once per request. Example outline for the digit model from chapter 08:

```python
from fastapi import FastAPI
from pydantic import BaseModel, Field
import numpy as np
from tensorflow import keras

model = keras.models.load_model("digits.keras")
app = FastAPI()

class Pixels(BaseModel):
    pixels: list[int] = Field(min_length=784, max_length=784)

@app.get("/health")
def health():
    return {"status": "ok", "model": "digits"}

@app.post("/predict")
def predict(item: Pixels):
    from fastapi import HTTPException
    if any(not 0 <= x <= 255 for x in item.pixels):
        raise HTTPException(status_code=422, detail="Pixels must be 0–255")
    image = np.array(item.pixels, dtype=np.float32).reshape(1,28,28,1) / 255
    probabilities = model.predict(image, verbose=0)[0]
    return {"digit": int(np.argmax(probabilities))}
```
Use a trusted locally trained model file, 784 grayscale pixels, and exactly the same normalization used at training. In a real service, validate size at the proxy, use suitable authentication/rate limits, and record non-sensitive metrics; do not log raw user images indiscriminately.

## Reliability gates
- All automated tests pass; invalid inputs are rejected rather than producing mysterious errors.
- Model is measured against a baseline on a held-out representative dataset.
- Know P95 latency, error rate and resource usage; alert on meaningful thresholds.
- Store only necessary logs; do not expose secrets in responses.
- Have a reproducible release and a documented rollback. A new model is not always better.

## Exercise
Package the API; test bad length, bad ranges and known validation examples; deploy locally in a container. Write a runbook: restart procedure, health checks, rollback and expected metrics.

- [Docker getting started](https://docs.docker.com/get-started/)
- [GitHub Actions documentation](https://docs.github.com/en/actions)
- [FastAPI testing](https://fastapi.tiangolo.com/tutorial/testing/)
- [MLflow documentation](https://mlflow.org/docs/latest/)
