# Verified results — 2026-12-02

Ubuntu WSL, Python 3.14.4, Docker Desktop Linux engine 29.9.1. One pytest run passed six tests and covered all 29 application statements. A separate disposable intentionally failing test returned exit code 1. The Python test client emitted an HTTPX deprecation warning.

The built image measured 205,098,129 bytes using docker image inspect. A loopback HTTP request returned {"status":"ok"} after startup, and docker exec id reported UID/GID 10001. These are local runner measurements.

kind attempted Kubernetes v1.37.0. kubeadm failed to create the administrator role binding because the local API server refused the connection on port 6443. kind cleaned its failed node. Docker storage resides on the nearly full Windows C: drive. Live Kubernetes rollout, pod replacement and rollback timings have no verified values. GitHub has no remote configured for this repository. A hosted Actions run and an authenticated Jenkins run require separate evidence.
