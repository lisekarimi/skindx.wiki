## 📦 Requirements
- Docker Desktop (with WSL2 on Windows recommended)  
- Docker Compose (included in Docker Desktop)  

## 🐳 Docker Compose

We use **Docker Compose** to manage multiple services in one stack:  
- 📓 **Notebooks** → Jupyter Lab + MLflow (for experiments & tracking)  
- 🌐 **App** → FastAPI (backend inference) + Streamlit (frontend UI)  

This ensures all components run consistently, share resources (e.g. GPUs), and can be started together with one command — or separately if needed.  

## ⚡ Run the Stack

Run **everything together**:

```bash
make up
````

Or run services **individually**:

* `make notebooks` → Start **Jupyter + MLflow** (ports `8888`, `5000`)
* `make app` → Start **FastAPI + Streamlit** (ports `8000`, `7860`)

Other useful commands:

* `make build` → Build all services
* `make down` → Stop all running services

ℹ️ More useful commands are available in the **Makefile** inside the repository.

## 🐳 Local Testing for Hugging Face Image

We provide `hf-*` commands in the Makefile to **build and test the Hugging Face Spaces image locally** (inside a Docker container) before pushing:

* `make hf-build` → Build Docker image for Hugging Face Spaces  
* `make hf-run` → Run the image locally (test it in Docker)  
* `make hf-stop` → Stop the local container  
  

