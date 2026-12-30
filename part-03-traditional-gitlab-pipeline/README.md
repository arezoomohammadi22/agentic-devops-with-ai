# Part 03 — Building a Traditional GitLab CI/CD Pipeline

**AI for DevOps Engineers | Hands-on lab | Suggested teaching time: 20 minutes (infrastructure prepared beforehand)**

## 1. Big picture

Before introducing Codex or MCP, we need a working deterministic CI/CD system and a reproducible failure. We will create a FastAPI application, resolve its dependencies, execute automated tests, build a Docker image and push it to the GitLab Container Registry. Then we will introduce a real dependency conflict on a feature branch, leaving `main` healthy.

```mermaid
flowchart LR
    A[Developer push] --> B[GitLab repository]
    B --> C[Install dependencies]
    C --> D[Run tests]
    D --> E[Build image]
    E --> F[GitLab Container Registry]
    C -->|Dependency conflict| G[Failed pipeline]
```

GitLab schedules jobs; GitLab Runner executes them using the Docker executor. No AI agent or deployment stage is required in this part.

## 2. Prepare the environment

Use a dedicated Ubuntu 24.04 lab VM for the runner, an existing GitLab instance with Container Registry enabled, and a workstation with Git, Docker and Python 3.12. The runner needs network access to GitLab, the registry, Docker Hub and PyPI. This lab assumes trusted TLS certificates and SSH access to GitLab. Replace example hostnames and namespaces with your own values.

### Install Docker Engine on the runner VM (if not already installed)

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl git
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
. /etc/os-release
printf 'deb [arch=%s signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu %s stable\n' "$(dpkg --print-architecture)" "$VERSION_CODENAME" | sudo tee /etc/apt/sources.list.d/docker.list >/dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo docker version
sudo docker run --rm hello-world
```

### Install GitLab Runner

Download and inspect the official repository setup script before running it.

```bash
curl -L \
  https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh \
  -o gitlab-runner-repo.sh
```
```bash
less gitlab-runner-repo.sh
```
```bash
sudo bash gitlab-runner-repo.sh

sudo apt-get update

sudo apt-get install -y gitlab-runner
```
```bash
sudo systemctl enable --now gitlab-runner
sudo systemctl status gitlab-runner --no-pager
gitlab-runner --version
```

## 3. Create the project and register the runner

In GitLab, create a blank private project named `agentic-devops-demo`. Do not initialize it with a README. Confirm that Container Registry is enabled. Open **Settings > CI/CD > Runners > Create project runner**. Set the tag to `docker`, disable running untagged jobs, and do not restrict the runner to protected branches only: the failure demonstration must run on a feature branch. Use only trusted project members on this dedicated lab runner.

Create the runner and copy its authentication token (`glrt-...`). Do not publish the token or show it in the recording. On the runner VM execute:

```bash
sudo gitlab-runner register
```
Enter the following values when prompted:

| Prompt | Value |
|---|---|
| GitLab instance URL | `https://gitlab.example.com` |
| Runner authentication token | Your newly created `glrt-...` token |
| Runner name | `agentic-devops-runner` |
| Executor | `docker` |
| Default Docker image | `python:3.12-slim` |

Runner tags are configured in GitLab when using the modern authentication-token workflow.

```bash
sudo gitlab-runner verify
```
Confirm that the runner is online in GitLab. Verification checks connectivity; a successful job is the actual execution test.

## 4. Create the application

On the workstation, create the project directory and all required files.

```bash
mkdir agentic-devops-demo

cd agentic-devops-demo

mkdir -p app tests

touch app/__init__.py
touch app/main.py
touch tests/test_app.py
touch requirements.txt
touch requirements-dev.txt
touch Dockerfile
touch .dockerignore
touch .gitignore
touch .gitlab-ci.yml
```
```text
agentic-devops-demo/
├── app/
│   ├── __init__.py
│   └── main.py
├── tests/
│   └── test_app.py
├── requirements.txt
├── requirements-dev.txt
├── Dockerfile
├── .dockerignore
├── .gitignore
└── .gitlab-ci.yml
```

### `app/__init__.py`

Leave this file empty. It marks the application directory as a Python package.

### `app/main.py`

```python
from fastapi import FastAPI

app = FastAPI(title="Agentic DevOps Demo")


@app.get("/")
def root():
    return {
        "message": "Agentic DevOps Demo"
    }


@app.get("/health")
def health():
    return {
        "status": "healthy"
    }
```
The root endpoint returns a simple message. The health endpoint confirms that the application responds to HTTP requests.

### `requirements.txt`

```text
fastapi==0.115.6
uvicorn==0.34.0
starlette==0.41.3
```
FastAPI depends on Starlette. We explicitly pin Starlette so that we can demonstrate a genuine resolver conflict later. These historical versions are intentional lab fixtures, not production recommendations.

### `requirements-dev.txt`

```text
-r requirements.txt

pytest==8.3.4
httpx==0.28.1
```
Development requirements include the runtime requirements plus Pytest and HTTPX. The test dependencies will not be installed in the application image.

### `tests/test_app.py`

```python
from fastapi.testclient import TestClient

from app.main import app

client = TestClient(app)


def test_root_endpoint():
    response = client.get("/")

    assert response.status_code == 200
    assert response.json() == {
        "message": "Agentic DevOps Demo"
    }


def test_health_endpoint():
    response = client.get("/health")

    assert response.status_code == 200
    assert response.json() == {
        "status": "healthy"
    }
```
TestClient sends requests to the application without starting a separate Uvicorn server. A failed assertion produces a nonzero exit code and fails the CI job.

## 5. Validate locally

Run the following commands from the project root. Python 3.12 and its venv module must be available.

```bash
python3.12 -m venv .venv

source .venv/bin/activate
```
```bash
python -m pip install -r requirements-dev.txt
```
```bash
python -m pytest -v
```
Expected: `2 passed`.

Start the application:

```bash
uvicorn app.main:app \
  --host 127.0.0.1 \
  --port 8000
```
In a second terminal:

```bash
curl http://127.0.0.1:8000/health
```
```json
{
  "status": "healthy"
}
```
Stop Uvicorn with Ctrl+C before continuing. If Python 3.12 is unavailable locally, the equivalent test can run in a container:

```bash
docker run --rm -v "$PWD:/src:ro" -w /src python:3.12-slim sh -c 'pip install -r requirements-dev.txt && python -m pytest -v -p no:cacheprovider'
```

## 6. Containerize the application

### `Dockerfile`

```dockerfile
FROM python:3.12-slim

WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

COPY requirements.txt .

RUN pip install --no-cache-dir \
    -r requirements.txt

COPY app/ ./app/

RUN useradd --create-home appuser

USER appuser

EXPOSE 8000

CMD ["uvicorn", "app.main:app", \
     "--host", "0.0.0.0", "--port", "8000"]
```
The dependency layer is built before copying application code, allowing Docker to reuse it when requirements are unchanged. Uvicorn runs as a non-root user and listens on port 8000.

### `.dockerignore`

```text
.git
.venv
__pycache__
.pytest_cache
wheelhouse
tests
requirements-dev.txt
.env
```
### `.gitignore`

```text
.venv/
__pycache__/
*.pyc
.pytest_cache/
wheelhouse/
test-report.xml
.env
```
Build and run locally (use `sudo docker` on Linux if your account does not have Docker access):

```bash
docker build -t agentic-devops-demo:local .
```
```bash
docker run --rm \
  --name agentic-devops-demo \
  -p 127.0.0.1:8000:8000 \
  agentic-devops-demo:local
```
From a second terminal:

```bash
curl http://127.0.0.1:8000/health
```
Expected: `{"status":"healthy"}`. Stop the foreground container with Ctrl+C.

## 7. Configure Docker-in-Docker (DinD)

The Docker executor starts a separate container for each job. Installing Docker on the runner host does not automatically give the job container access to a Docker daemon. Our build job uses a Docker CLI container and a separate DinD service with TLS on port 2376.

```mermaid
flowchart LR
    A[Runner host Docker Engine] --> B[Job container: Docker CLI]
    A --> C[Service container: Docker daemon]
    B -->|TLS 2376| C
    C --> D[GitLab Container Registry]
```

On the runner VM, edit the existing runner configuration. Preserve its URL, authentication token and other settings.

```bash
sudo nano /etc/gitlab-runner/config.toml
```
```toml
[runners.docker]
  image = "python:3.12-slim"
  privileged = true
  volumes = ["/certs/client", "/cache"]
```
```bash
sudo systemctl restart gitlab-runner
```
```bash
sudo gitlab-runner verify
sudo systemctl status gitlab-runner --no-pager
```

**Security:** privileged mode weakens container isolation. Use this configuration only on a dedicated disposable lab runner with trusted code. Do not mount the host Docker socket into these jobs. The `/certs/client` volume shares the DinD client certificates with the job container.

## 8. Implement the CI/CD pipeline

The complete file below is the only pipeline configuration needed for Part 03. Create it in the project root.

### `.gitlab-ci.yml`

```yaml
stages:
  - install
  - test
  - build

default:
  tags:
    - docker

install_dependencies:
  stage: install
  image: python:3.12-slim

  script:
    - python -m pip download
      --only-binary=:all:
      --dest wheelhouse
      -r requirements-dev.txt

  artifacts:
    paths:
      - wheelhouse/
    expire_in: 1 hour

run_tests:
  stage: test
  image: python:3.12-slim

  dependencies:
    - install_dependencies

  script:
    - python -m pip install
      --no-index
      --find-links=wheelhouse
      -r requirements-dev.txt

    - python -m pytest -v
      --junitxml=test-report.xml

  artifacts:
    when: always
    reports:
      junit: test-report.xml
    expire_in: 1 day

build_container:
  stage: build
  image: docker:27.5.1-cli

  services:
    - name: docker:27.5.1-dind
      alias: docker

  dependencies: []

  variables:
    DOCKER_HOST: tcp://docker:2376
    DOCKER_TLS_CERTDIR: "/certs"
    DOCKER_TLS_VERIFY: "1"
    DOCKER_CERT_PATH: "/certs/client"

  before_script:
    - docker info

    - echo "$CI_REGISTRY_PASSWORD" |
      docker login
      -u "$CI_REGISTRY_USER"
      --password-stdin
      "$CI_REGISTRY"

  script:
    - docker build
      -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
      .

    - docker push
      "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
```
### Walk through the configuration

- `stages` defines the order: install, test, build. Jobs in later stages do not run after an ordinary earlier-stage failure.
- `default.tags` selects the runner tagged `docker`.
- `install_dependencies` uses `pip download` to resolve and download binary packages into `wheelhouse/`. GitLab uploads the directory as an artifact. No installed Python environment is shared between jobs.
- `run_tests` downloads that artifact and installs packages offline using `--no-index`. Pytest generates a JUnit report that GitLab can display.
- `build_container` starts a TLS-enabled DinD service. `docker info` checks daemon connectivity. GitLab provides registry credentials through predefined CI variables. The image is tagged with the short commit SHA and pushed to the registry. The build installs runtime dependencies separately from the test wheelhouse.

## 9. Push the healthy baseline

Ensure Git author identity and GitLab SSH authentication are configured. If necessary, set your Git author name and email locally after `git init`.

```bash
git init -b main

git add .

git commit -m "Initialize application and CI/CD pipeline"
```
```bash
git remote add origin \
  git@gitlab.example.com:devops/agentic-devops-demo.git
```
```bash
git push -u origin main
```
Open **Build > Pipelines** in GitLab and inspect each job log. The expected result is:

| Stage | Job | Expected status |
|---|---|---|
| install | install_dependencies | Passed |
| test | run_tests | Passed (2 tests) |
| build | build_container | Passed |

Open **Deploy > Container Registry** and verify the image tag matches the commit short SHA. Record the successful pipeline ID and full commit SHA for later parts.

```bash
git rev-parse HEAD
git rev-parse --short=8 HEAD
```

## 10. Introduce a real dependency failure

Do not break `main`. Create a feature branch from the healthy baseline.

```bash
git switch -c feature/dependency-update
```
Replace the contents of `requirements.txt` with the following:

```text
fastapi==0.115.6
uvicorn==0.34.0
starlette==0.20.4
```
Alternatively, on Linux, make exactly the same change with:

```bash
sed -i 's/starlette==0.41.3/starlette==0.20.4/' requirements.txt
git diff -- requirements.txt
```

```bash
git add requirements.txt

git commit -m "Update Starlette dependency"

git push -u origin feature/dependency-update
```
Open the new feature branch pipeline in GitLab. The dependency resolver should reject the incompatible Starlette version. The expected log resembles:

```text
ERROR: Cannot install fastapi==0.115.6 and starlette==0.20.4
because these package versions have conflicting dependencies.
fastapi 0.115.6 depends on starlette>=0.40.0 and starlette<0.42.0
ERROR: ResolutionImpossible
```

| Stage | Expected status |
|---|---|
| install | Failed |
| test | Skipped / not executed |
| build | Skipped / not executed |

Record the failed pipeline ID, project ID, failed job ID and commit SHA. Leave the feature branch broken for Part 04. Do not revert the dependency yet.

## 11. Troubleshooting checklist

| Symptom | Check |
|---|---|
| Pending job | Runner online, matching `docker` tag, feature branch eligibility |
| Cannot connect to Docker daemon | DinD service logs, privileged mode, `DOCKER_HOST`, shared client certificates |
| Registry authentication error | Registry enabled, predefined CI variables, registry hostname and TLS trust |
| x509 certificate error | Install the appropriate trusted CA on runner/helper and DinD where required; do not disable verification |
| Dependency download fails on main | PyPI connectivity, Python 3.12, package availability and exact pins |
| Tests cannot import app | Run `python -m pytest` from repository root; confirm `app/__init__.py` exists |
| Local port already in use | Stop the previous Uvicorn process or container |

## 12. Final checkpoint and transition to Part 04

We now have a deterministic CI/CD layer, a healthy baseline and a real failed pipeline. In Part 04, the Codex-based agent will retrieve the pipeline metadata, failed job log, commit diff and repository files through a custom read-only GitLab MCP server. The application paths, job names, dependency versions and branch names in this lab are deliberately aligned with that next part.

**Instructor note:** Prepare GitLab, Docker, registry access and runner registration before recording if the 20-minute target is strict. The code is a classroom lab and has not been executed end-to-end against your GitLab instance. The pinned dependencies and Docker images are retained from the original scenario; review them before any production use.

## References

- [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [GitLab Runner registration](https://docs.gitlab.com/runner/register/)
- [GitLab Docker executor](https://docs.gitlab.com/runner/executors/docker/)
- [Docker-in-Docker with TLS](https://docs.gitlab.com/ci/docker/docker_in_docker/)
- [Registry authentication](https://docs.gitlab.com/ci/docker/authenticate_registry/)
