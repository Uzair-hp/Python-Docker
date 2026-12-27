# Python Docker Dev Example

A modern Python FastAPI application demonstrating a containerized development workflow with PostgreSQL, Docker Compose Watch, Docker Secrets, and automated CI/CD via GitHub Actions.

## 🚀 Features

- **FastAPI**: Web framework with automatic OpenAPI/Swagger documentation.
- **SQLModel & PostgreSQL**: ORM and database models with automatic table creation on startup.
- **Dockerized**: Non-root container image (`appuser`) and multi-service Docker Compose setup with `develop.watch`.
- **Docker Secrets**: Database credentials loaded from `db/password.txt` via `POSTGRES_PASSWORD_FILE`.
- **Code Quality & CI/CD**: Automated `pre-commit` (`ruff`), `pyright` strict type checking, and Docker Hub image builds via GitHub Actions.

## 🛠️ Getting Started

### Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Git](https://git-scm.com/)

### Local Development

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Uzair-hp/Python-Docker.git
   cd Python-Docker
   ```

2. **Start the application:**
   Use Docker Compose to spin up the FastAPI server and PostgreSQL database:
   ```bash
   docker compose up --build
   ```
   Or run with live rebuilds on file changes:
   ```bash
   docker compose watch
   ```

3. **Access the API:**
   - **API Home**: [http://localhost:8001/](http://localhost:8001/)
   - **Interactive Docs (Swagger)**: [http://localhost:8001/docs](http://localhost:8001/docs)

### API Endpoints

- `GET /` — Returns `"Hello, Aibaaa!"`
- `POST /heroes/` — Creates a new `Hero` record (`name`, `secret_name`, optional `age`)
- `GET /heroes/` — Lists all `Hero` records

### Database Configuration

The database password is stored in `db/password.txt` and mounted as the `db-password` Docker Secret (`/run/secrets/db-password`). Both the `server` and `db` services read it via `POSTGRES_PASSWORD_FILE` (with `POSTGRES_PASSWORD` also supported by `config.py`).

## 🧹 Code Quality

Run linting and formatting locally using `ruff`, `pre-commit`, and `pyright`:

```bash
ruff check .
ruff format --check .
pyright
```

## 🧪 CI/CD Pipeline

This project uses GitHub Actions (`.github/workflows/build.yml`) on pushes to `main`:

1. **`lint-test`**: Installs `requirements.txt` on Python 3.12, runs `pre-commit run --all-files`, and runs `pyright`.
2. **`build_and_push`**: Checks out the repository, logs into Docker Hub, and builds/pushes `vars.DOCKER_USERNAME/python-docker:latest`.

### Required GitHub Secrets & Variables

- `vars.DOCKER_USERNAME`: Your Docker Hub username (e.g., `ujer01`).
- `secrets.DOCKERHUB_TOKEN`: Your Docker Hub Personal Access Token.

## 📦 Docker Image

Pull the latest image from Docker Hub:

```bash
docker pull ujer01/python-docker:latest
```
