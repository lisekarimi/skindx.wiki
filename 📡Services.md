Once the stack is running, you can access the following interfaces:  

* 🌐 Streamlit UI → [http://localhost:7860/](http://localhost:7860)
* ⚙️ FastAPI Docs (Swagger) → [http://localhost:8000/docs](http://localhost:8000/docs)
* 📓 Jupyter/MLflow → `http://localhost:8888`  
  > The first time you start notebooks, Jupyter requires an **access token**.  
  > Copy the full URL with `?token=...` from the container logs (shown in your terminal).  
  > Inside this environment, you can access **data exploration notebooks** and **MLflow** for experiment tracking.  

