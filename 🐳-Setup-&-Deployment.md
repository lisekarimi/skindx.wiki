## 📦 Requirements
- Docker Desktop (with WSL2 on Windows recommended)  
- Docker Compose (included in Docker Desktop)  

## 🐳 Docker Compose

We use **Docker Compose** to manage multiple services in one stack:  
- 📓 **Notebooks** → Jupyter Lab + MLflow (for experiments & tracking)  
- 🌐 **App** → FastAPI (backend inference) + Streamlit (frontend UI)  

This ensures all components run consistently, share resources (e.g. GPUs), and can be started together with one command — or separately if needed.  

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


## 🐳 Docker Container

Besides Docker Compose, you can also run the app directly in a **standalone Docker container** using the Hugging Face–ready image.  

Makefile commands:  
- `make hf-build` → Build the app image  
- `make hf-run` → Run the app locally in Docker (exposes ports `7860` for Streamlit, `8000` for FastAPI)  
- `make hf-stop` → Stop the running container  

This is useful if you want to test the app **outside of Docker Compose**, in the same way it runs on Hugging Face Spaces.  

## 🚀 Deployment to Hugging Face Spaces

Deployment is automated with **GitHub Actions**.  
You can also test it locally with [`act`](https://github.com/nektos/act).  

### Prerequisites
1. Create a Space on Hugging Face (Docker SDK).  
2. Add the following secrets to your `.env`:  

```env
HF_TOKEN=your_hf_token
HF_USERNAME=your_hf_username
GIT_USERNAME=your_git_username
GIT_USER_EMAIL=your_git_email
````

### Run Deployment Workflow Locally
Use the predefined command from **act.mk**:

```bash
make -f act.mk test-hf
```
