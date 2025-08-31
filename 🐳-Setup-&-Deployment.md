## Requirements
- Docker Desktop (with WSL2 on Windows recommended)  
- Docker Compose (included in Docker Desktop)  

## Run the Stack
```bash
docker compose up --build
````

Or with Makefile:

```bash
make up
```

ℹ️ More useful commands are available in the **Makefile** inside the repository,

For deployment to **Hugging Face Spaces**, there are separate `hf-*` commands (e.g. `make hf-build`, `make hf-run`, `make hf-stop`) to build, test, and run the Docker image locally before pushing.