# SecureShip

SecureShip is a shipment tracking application built with FastAPI and PostgreSQL. It lets users create shipments, track their progress, and update delivery status.

The project also includes a DevSecOps pipeline that tests the application, scans Docker images, generates an SBOM, and signs verified images before publishing them.

## Live Demo

- **Application:** https://secureship-1sce.onrender.com
- **API Documentation:** https://secureship-1sce.onrender.com/docs
- **Health Check:** https://secureship-1sce.onrender.com/health
- **API Status:** https://secureship-1sce.onrender.com/api/v1/status

## Features

- Create shipments with sender, receiver, destination, and item details.
- Generate a tracking code for each shipment.
- View shipment details and status history.
- Update shipment progress.
- Store shipment data in PostgreSQL.
- Run automated tests and security scans through GitHub Actions.

Shipment statuses:

`Created → In transit → Out for delivery → Delivered`

## DevSecOps Pipeline

The GitHub Actions pipeline has two main jobs.

### 1. Build and Scan

Runs on pull requests and pushes.

- Runs tests using pytest.
- Builds the Docker image.
- Scans the image with Trivy.
- Blocks the pipeline if fixable CRITICAL vulnerabilities are found.
- Generates an SPDX SBOM using Syft.

### 2. Publish and Sign

Runs after a successful push to `main`, provided the build and scan job passes.

- Publishes the Docker image to GitHub Container Registry (GHCR).
- Signs the image using Cosign and GitHub OIDC.
- Verifies the image signature.

The pipeline passes the scanned image to the publishing job, so the image that gets released is the same one that was scanned.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python, FastAPI | Backend API |
| HTML, CSS, JavaScript | Frontend |
| PostgreSQL | Database |
| Neon | Hosted PostgreSQL |
| SQLAlchemy | Database operations |
| Alembic | Database migrations |
| Docker | Containerization |
| GitHub Actions | CI/CD pipeline |
| pytest | Automated testing |
| Trivy | Container security scanning |
| Syft | SBOM generation |
| Cosign | Image signing and verification |
| Render | Application hosting |

## Project Structure

```text
secureship/
├── .github/
│   ├── dependabot.yml
│   └── workflows/
│       └── secure-pipeline.yml
├── app/
│   ├── static/
│   │   ├── app.js
│   │   ├── index.html
│   │   └── style.css
│   ├── crud.py
│   ├── database.py
│   ├── dependencies.py
│   ├── main.py
│   ├── models.py
│   └── schemas.py
├── migrations/
│   └── versions/
├── scripts/
├── tests/
├── docs/
├── Dockerfile
├── Makefile
├── alembic.ini
├── requirements.txt
├── requirements-dev.txt
└── pytest.ini
```

## Getting Started

### Requirements

- Git
- Python 3.12 or newer
- PostgreSQL
- Docker (optional for local development)

### 1. Clone the repository

```bash
git clone https://github.com/chitra404/secureship.git
cd secureship
```

### 2. Create a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements-dev.txt
```

### 4. Configure the database

Create a PostgreSQL database for local development.

Set its connection URL:

```bash
export DATABASE_URL="postgresql+psycopg://USER:PASSWORD@HOST:PORT/DATABASE"
```

Replace the example values with your database credentials.

Never commit database credentials or real connection URLs to Git.

### 5. Apply database migrations

```bash
alembic upgrade head
```

### 6. Start the application

```bash
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Open http://127.0.0.1:8000 in your browser.

API documentation is available at http://127.0.0.1:8000/docs.

## Database and Deployment

SecureShip uses PostgreSQL for persistent shipment storage.

The current production setup uses:

- **Neon:** Hosted PostgreSQL database.
- **Render:** Docker-based application hosting.
- **Alembic:** Database schema migrations.

The application reads its database connection from the `DATABASE_URL` environment variable.

Database migrations are applied when the Docker container starts.

For local development, configure your own PostgreSQL database. For production, configure the Neon connection URL through Render's environment variables.

Keep database credentials out of source code and GitHub.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Application frontend |
| GET | `/health` | Health check |
| GET | `/api/v1/status` | Service status and shipment count |
| GET | `/api/v1/shipments` | List shipments |
| POST | `/api/v1/shipments` | Create a shipment |
| GET | `/api/v1/shipments/{code}` | Get shipment details |
| POST | `/api/v1/shipments/{code}/advance` | Advance shipment status |
| GET | `/docs` | Interactive API documentation |

## Database Migrations

Alembic manages database schema changes.

Create a migration after changing the models:

```bash
alembic revision --autogenerate -m "describe the change"
```

Review the generated migration before applying it.

Apply migrations:

```bash
alembic upgrade head
```

Check the current migration:

```bash
alembic current
```

Check whether model definitions match the database schema:

```bash
alembic check
```

## Running Tests

Tests use a separate PostgreSQL database.

Configure its connection:

```bash
export TEST_DATABASE_URL="postgresql+psycopg://USER:PASSWORD@HOST:PORT/TEST_DATABASE"
```

Run the test suite:

```bash
python -m pytest -v
```

The test setup creates and cleans up its own tables and test data. Never use a production database for testing.

## Running Security Checks Locally

With Trivy and Syft installed:

```bash
make scan
make sbom
```

Run the available project checks:

```bash
make check
```

Some checks may be skipped if the required tools are not installed.

## GitHub Actions

After pushing changes to `main`, open the Actions tab in the GitHub repository to view the pipeline results.

A successful run provides:

- Test results.
- Docker build and Trivy scan results.
- SBOM artifacts.
- Published image in GHCR.
- Image digest and Cosign verification results.

Pull requests can run the build and scan job but cannot publish or sign images.

## Security Notes

- Only successful builds and scans can proceed to image publishing.
- Pull requests do not receive publishing permissions.
- Cosign uses GitHub OIDC for keyless image signing.
- Workflow actions are pinned to commit SHAs.
- Dependabot helps track dependency updates.
- The Trivy gate blocks fixable CRITICAL vulnerabilities.

A successful scan does not guarantee that an application has no security issues. Image signatures verify the signing identity, not the overall security of the application.

SecureShip is a learning and demonstration project. Review its access controls and deployment configuration before using it with real customer or shipment data.

## Useful Commands

| Command | Purpose |
|---|---|
| `make setup` | Set up the development environment |
| `make check` | Run project checks |
| `make scan` | Scan the Docker image |
| `make sbom` | Generate an SBOM |
| `./scripts/verify-image.sh OWNER/REPO sha256:DIGEST` | Verify a published image |
| `./scripts/demo-gate.sh start` | Start the release-gate demo |
| `./scripts/demo-gate.sh cleanup` | Clean up the demo branch |

## Links

- **GitHub:** https://github.com/chitra404/secureship
- **Live Application:** https://secureship-1sce.onrender.com
- **API Documentation:** https://secureship-1sce.onrender.com/docs
