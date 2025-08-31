We welcome contributions to SKINDX! Please follow these guidelines:

---

## 🧹 Code Style
- Use **Ruff** for linting and formatting.  
- Keep code clean, simple, and well-documented.  

---

## 📝 Commits
- Follow **Conventional Commits** (enforced via Commitizen).  
- Keep commit messages clear and concise.  

---

## 🔒 Security
- Run `make security-scan` before pushing to catch secrets, vulnerabilities, and code issues.  
- Pre-commit hooks (Gitleaks, commit checks) must be installed with:  
  ```bash
  make hooks
````

---

## 📦 Dependencies

* All dependencies must be declared in **pyproject.toml**.
* Keep them organized by extras (`app`, `test`, etc.).
* Update versions responsibly.

---

## 📝 Versioning & Changelog

* Update the **version** in `pyproject.toml` when needed.
* Reflect changes in **CHANGELOG.md**.

---

## 🧪 Testing

## 🧪 Testing

* Write **Pytest** unit tests for new logic.  
* Ensure `make test` passes before opening a PR.  
* Focus tests on **business logic**, not Streamlit UI.  
* Maintain at least **70% coverage** for the model and application logic.  
* UI components (Streamlit) are intentionally excluded from coverage.  

---

## 📓 Notebooks

* Use **MLflow** to track experiments, parameters, and metrics.
* Document major results in the Wiki if relevant.

---

✅ All contributions are automatically validated by the **CI/CD pipeline** (linting, tests, security, deployment).
