# Model Deployment with FastAPI, Docker and MLflow

## Architecture
Data preparation/training → MLflow experiment tracking → versioned model artifact → FastAPI inference service → Docker image → health checks, logs, and monitoring.

## API contract
- GET /health: service and model-load status.
- POST /predict: validate structured input and return prediction plus model version.
- Use Pydantic schemas and clear errors for invalid inputs.
- Do not expose secrets, stack traces, or sensitive training data.

## Operational requirements
- Pin dependencies and record runtime versions.
- Load the model once at startup.
- Bundle preprocessing with the estimator.
- Add request timeouts, payload limits, and structured logs.
- Store secrets outside source code and document artifact location.

## Local commands
```bash
mlflow ui
uvicorn app.main:app --host 0.0.0.0 --port 8000
docker build -t ds-model-api:dev .
docker run --rm -p 8000:8000 ds-model-api:dev
```

## Acceptance checklist
- [ ] API request/response schemas and examples are documented.
- [ ] Model version maps to an MLflow run.
- [ ] Docker build and smoke test are reproducible.
- [ ] Include tests for malformed input and missing artifacts.
- [ ] Document monitoring, rollback, and drift limitations.