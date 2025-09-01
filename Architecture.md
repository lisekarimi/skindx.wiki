SKINDX has three main components:

- **Frontend (Streamlit)** → Web UI for uploading skin images and showing results.  
- **Backend (FastAPI)** → Runs the ResNet-50 model and returns predictions.  
- **Notebooks (Jupyter + MLflow)** → Used for dataset exploration, training, and evaluation.  

All services run together with **Docker Compose**, ensuring consistent environments.

![Architecture](https://github.com/lisekarimi/skindx/blob/main/assets/static/arch.png?raw=true)