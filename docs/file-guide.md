# File guide

| File or directory | Purpose |
|---|---|
| `app/main.py` | Defines the HTTP routes and request metrics. Readiness is deliberately simple because the API has no database dependency. |
| `tests/test_main.py` | Checks responses and Prometheus instrumentation without starting an external web server. |
| `requirements.txt` | Pins direct runtime packages. |
| `requirements-dev.txt` | Adds testing and coverage packages. |
| `Dockerfile` | Installs dependencies in a build stage and copies only runtime files into the pinned, non-root final image. |
| `.dockerignore` | Keeps local environments, Git history and credentials out of the image build context. |
| `kubernetes/deployment.yaml` | Defines two replicas, resource bounds, probes and container permissions. |
| `kubernetes/service.yaml` | Provides a stable cluster address and selects matching application pods. |
| `kubernetes/configmap.yaml` | Supplies non-secret application settings. |
| `scripts/deploy.sh` | Checks the cluster, loads a uniquely tagged image, applies manifests, waits for rollout and tests HTTP. |
| `.github/workflows/ci.yml` | Runs tests, builds the image and blocks HIGH/CRITICAL scan findings on GitHub. |
| `Jenkinsfile` | Runs local delivery on the trusted `portfolio-local` agent and archives test/scan reports. |
| `docs/results.md` | Separates measured facts from limitations and failed attempts. |

`set -euo pipefail` stops Bash on failed commands, undefined variables and failed pipeline components. The deployment script creates a temporary Kustomize configuration so it can select the image tag without editing the committed manifest. Its exit trap stops the temporary port-forward and removes its temporary files.

The local Jenkins controller is authenticated and bound to loopback. Keep its credentials and agent connection secret outside Git. Set controller executors to zero, create a dedicated agent labeled `portfolio-local`, and configure a Pipeline from SCM using this repository's trusted main branch and `Jenkinsfile`. The agent needs Python, Docker, kind, kubectl, Trivy and the lab kubeconfig. Never execute untrusted pull requests on it.
