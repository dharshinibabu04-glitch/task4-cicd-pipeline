# Task 4: CI/CD Pipeline with GitHub Actions

![CI Pipeline](https://github.com/dharshinibabu04-glitch/task4-cicd-pipeline/actions/workflows/ci.yml/badge.svg)

## What CI and CD Mean for This Project
- **Continuous Integration (CI):** Every push or pull request automatically installs dependencies, runs 3 automated `pytest` checks, and verifies the Docker image builds cleanly so broken code is caught early.
- **Continuous Delivery (CD):** Keeps the `main` branch tested, containerized, and ready to deploy without manual steps.

## Workflow Steps (`.github/workflows/ci.yml`)
1. **Check out code:** Pulls the repository onto the GitHub runner.
2. **Set up Python:** Configures Python 3.11.
3. **Install dependencies:** Installs Flask and pytest from `requirements.txt`.
4. **Run automated tests:** Executes the 3 tests in `test_app.py`.
5. **Build Docker image:** Runs `docker build` to confirm the `Dockerfile` succeeds.

## Pipeline Screenshots
- **Failed Run (intentional broken test on a branch):** *(upload/paste screenshot here)*
- **Passing Run (green build on `main`):** *(upload/paste screenshot here)*
