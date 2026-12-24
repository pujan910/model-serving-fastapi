# Model Serving with FastAPI, Docker and Google Cloud

📅 **February 2026** (class project) · tidied for GitHub in December 2026

Three ways to put a small machine learning model behind a web API, so any app can send numbers and get a prediction back.

| Version | Model | Folder |
|---|---|---|
| **Cloud Run:** a FastAPI container | Iris flower classifier | repo root |
| **Cloud Functions:** no server to manage | Iris flower classifier | `cloud_function/` |
| **Docker Compose:** health check, input checks and tests | Small linear regression | `docker_service/` |

The models are simple on purpose. The point of the project is the serving, packaging and testing around them.

## Run it with Docker

```bash
docker build -t iris-api .
docker run -p 8080:8080 iris-api
```

```bash
curl -X POST http://localhost:8080/predict \
  -H "Content-Type: application/json" \
  -d '{"features": [5.1, 3.5, 1.4, 0.2]}'
# {"prediction":0}
```

Interactive API docs are at <http://localhost:8080/docs>.

## Deploy to Cloud Run

```bash
gcloud run deploy iris-api --source . --region us-central1
```

## Tests

GitHub Actions runs the tests on every push. They cover a good request, missing input and empty input.

```bash
pip install -r docker_service/app/requirements.txt
python -m pytest docker_service/tests -q
```

## Built with

Python, FastAPI, scikit-learn, Docker, GitHub Actions, Google Cloud Run, Google Cloud Functions

*Built for a graduate MLOps course at the University of Illinois Chicago.*
