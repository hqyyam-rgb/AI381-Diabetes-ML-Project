# AI381 Diabetes ML Project

An end-to-end machine learning and MLOps service for diabetes prediction built on the Pima Indians Diabetes Dataset, covering preprocessing, MLflow tracking, promotion gating, FastAPI inference, containerization, CI/CD, and Kubernetes deployment.

## Dataset & Problem Overview

- **Dataset:** Pima Indians Diabetes Dataset
- **Task:** Binary classification (`Outcome`) using 8 clinical and demographic features (`Pregnancies`, `Glucose`, `BloodPressure`, `SkinThickness`, `Insulin`, `BMI`, `DiabetesPedigreeFunction`, `Age`).
- **Data Cleaning:** Invalid zero values in clinical features (`Glucose`, `BloodPressure`, `SkinThickness`, `Insulin`, `BMI`) are treated as missing and handled inside the preprocessing/training pipeline.

## ML Pipeline & Promotion Gate

- **Models Evaluated:** Logistic Regression, Random Forest, and Gradient Boosting (`src/train.py`), using cross-validation on the training split and logging runs to MLflow.
- **Promotion Gate (`src/promotion_gate.py` & `src/promote.py`):** Compares candidate CV F1 against the current Champion (`MIN_GAIN = 0.005`).
  - Exit code `0`: Promoted (or initial Champion registered).
  - Exit code `3`: Blocked (Champion unchanged).
  - Other exit codes: Execution/validation error.

## LLM Evaluation & Model Selection — Taimaa Faisal

This component evaluates the diabetes assistant's responses and supports model selection through predefined golden test cases.

### Model Selection

- Evaluated lightweight language models for the diabetes assistant.
- The selected deployment model is `qwen2.5:1.5b`, configured in the Kubernetes deployment.
- Model evaluation focuses on response quality and expected assistant behavior.

### Golden-Set Evaluation

The evaluation suite covers different interaction scenarios:

- **Tool-related cases:** Check whether the assistant handles tool-based requests correctly.
- **Missing-information cases:** Evaluate responses when required information is unavailable.
- **General-information cases:** Check responses to diabetes-related questions.

The evaluation checks expected keywords and required or forbidden response elements.

### Evaluation Pipeline & CI Integration

- Evaluation logic is implemented in `llm_eval/evaluate.py`.
- The deployed model is read from the deployment configuration.
- Results are compared against a configured baseline.
- The LLM evaluation runs as part of the CI/CD workflow.
- A failed evaluation can block subsequent build and deployment stages.

### Evaluation Artifacts

| File | Description |
|---|---|
| `llm_eval/evaluate.py` | Golden-set evaluation and baseline gate logic |
| `evaluation/results/evaluation_report.json` | Evaluation report |
| `MODEL_MEMO.md` | Model selection notes and findings |
| `run_taimaa.ps1` | Local helper script |

### Contribution

Taimaa Faisal: LLM model evaluation, model-selection analysis, golden test-case evaluation, documentation, and CI evaluation integration.

## Project Structure

```text
.
├── .github/workflows/             # CI/CD & GitOps workflows
├── data/diabetes.csv              # Dataset used for training and CI
├── evaluation/                    # Evaluation reports and artifacts
├── llm_eval/                      # LLM evaluation logic and test cases
├── k8s/                           # Kubernetes manifests
├── models/                        # Exported champion model (.pkl)
├── src/                            # Training, MLflow gate, export, and FastAPI app
├── tests/                          # Unit and integration tests (pytest)
├── ARCHITECTURE.md                # System architecture & Mermaid diagram
├── RUNBOOK.md                     # Operations, rollout verification, and rollback
├── COST.md                        # Infrastructure cost analysis
├── MODEL_MEMO.md                  # LLM model-selection notes
├── run_taimaa.ps1                 # Local helper script
├── Dockerfile                     # Multi-stage container build
├── requirements.txt               # Runtime dependencies
└── requirements-dev.txt           # Development & training dependencies
```

## Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements-dev.txt
```

### 2. Run API Locally

```bash
uvicorn src.api:app --host 0.0.0.0 --port 8000
```

### 3. Training, Promotion Gate & Tests

```bash
python -m pytest -v
python -m src.train
python -m src.promote --batch-id <uuid>
python -m src.export
```

### 4. Kubernetes Deployment (minikube)

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl apply -f argocd/application.yaml
kubectl get application -n argocd
kubectl port-forward svc/diabetes-api 8000:8000
```

## API Endpoints

- `GET /health` — Service and model readiness status.
- `POST /predict` — Predict diabetes class and probability from the 8 input features.

## Project Documentation

- `ARCHITECTURE.md` — System components, data/deployment flow, and Mermaid diagram.
- `RUNBOOK.md` — Startup, rollout status check, sample `curl` request, and rollback steps.
- `COST.md` — Local vs. cloud resource and cost considerations.
- `MODEL_MEMO.md` — LLM model-selection notes and findings.

## Known Limitations

- MLflow tracking currently uses a local SQLite backend (`mlflow.db`) rather than a shared centralized server.
- Model promotion evaluates a single metric (`CV F1`) on the dataset split and is run manually rather than automatically inside CI.
- Gate threshold (`0.005`) is smaller than CV F1 standard deviation, so small gains may be noise.
- The committed model is exported manually; CI validates the pipeline but does not overwrite `models/`.

## Team

- **Taimaa Faisal:** Model training, MLflow tracking, promotion gate, gate tests, and LLM evaluation/model selection.
- **Ruaa:** FastAPI service, Pydantic validation, and API tests.
- **Hala:** Testing suite, multi-stage `Dockerfile`, and `.dockerignore`.
- **Rawd:** CI/CD and GitOps pipeline (`.github/workflows/`).
- **Rawan Altheeb:** Kubernetes manifests (`k8s/`), `ARCHITECTURE.md`, `RUNBOOK.md`, and `COST.md`.
