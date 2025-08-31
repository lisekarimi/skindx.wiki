This project uses **GitHub Actions** to automate quality checks, security, and deployment.  

## 🔒 Security Scan
- Runs **Gitleaks** to detect secrets in the codebase.  
- Triggered on every push and pull request.  
- Also included as a **pre-push hook** (via pre-commit).  

Additionally, you can run all security checks manually with the Makefile:  

```bash
make security-scan
````

This runs:

* 🕵️ **Gitleaks** → Detect secrets
* 📦 **pip-audit** → Check for vulnerable Python packages
* 🛡️ **Bandit** → Scan source code for security issues

👉 Use this before committing/pushing to ensure the codebase is clean.


## 🧹 Code Quality

* **Ruff** → Enforces linting and formatting standards.
* **Pytest** → Runs unit tests and generates coverage reports.
* Runs automatically on push, pull request, or manual trigger.


## 🚀 Deployment

* Dedicated workflow to **deploy the app to Hugging Face Spaces**.
* Builds Docker image, pushes it to the Space repo, and updates version.
* Deployment requires manual confirmation (`workflow_dispatch`).


## 🛡️ Local Git Hooks

This project also uses **pre-commit hooks** to catch issues early:

* Ruff lint + format at commit
* Commitizen for conventional commit messages
* Commit message length check (≤ 50 chars first line)
* Gitleaks (pre-push)
* Branch check (pre-push, prevents pushing if behind remote)

👉 Run this once to install hooks:

```bash
make hooks
```
---

✅ Together, CI/CD pipelines + local Git hooks ensure secure, consistent, and high-quality contributions.

