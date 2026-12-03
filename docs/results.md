# Verified results â€” 2026-12-02

Ubuntu WSL, Python 3.14.4, Docker Desktop Linux engine 29.9.1. One pytest run passed six tests and covered all 29 application statements. A separate disposable intentionally failing test returned exit code 1. The Python test client emitted an HTTPX deprecation warning.

The built image measured 205,098,129 bytes using docker image inspect. A loopback HTTP request returned {"status":"ok"} after startup, and docker exec id reported UID/GID 10001. These are local runner measurements.

kind attempted Kubernetes v1.37.0. kubeadm failed to create the administrator role binding because the local API server refused the connection on port 6443. kind cleaned its failed node. Docker storage resides on the nearly full Windows C: drive. That initial attempt produced no rollout timings. The later hosted CI and successful local delivery and rollback results are recorded below.

## Hosted CI verification

The [initial run](https://github.com/ShivamSharma317/secure-cicd-kubernetes/actions/runs/47024210141) blocked a working image with **59 HIGH findings**. Some Debian base packages had no available fixed version. The Dockerfile was changed to a multi-stage build using separate pinned Chainguard build and runtime images. Runtime dependencies are copied without the build environment.

The [remediation run](https://github.com/ShivamSharma317/secure-cicd-kubernetes/actions/runs/47024756354) passed all stages in **53 seconds** (job start to completion). Its archived Trivy JSON contained **zero HIGH or CRITICAL findings** on the scanned image. Results depend on the image and database date. An [isolated intentional failure](https://github.com/ShivamSharma317/secure-cicd-kubernetes/actions/runs/47024493569) also stopped the workflow at pytest. The temporary branch was removed after collecting evidence.

The remediated runtime measured 34,259,758 bytes in the dedicated VM, served HTTP 200 and ran Python 3.15.2 as UID 10001. The original slim image was 205,098,129 bytes. Both sizes come from docker image inspect.

## Authenticated Jenkins and revision rollback

On December 3, local Jenkins build **5** completed successfully on the dedicated `portfolio-local` agent. It tested commit `8366119437adaa1c8bcadd17c66bed073f1cd1d6`, passed all six tests, built `health-api:8366119437ad-5`, passed Trivy with **zero HIGH/CRITICAL findings**, deployed to `kind-devops-lab` and passed the HTTP smoke test. Jenkins recorded **789.653 seconds** for the whole build in this slow nested VM. The controller had zero executors and required authentication; the separate agent executed the trusted repository.

A subsequent explicit revision test rolled out `health-api:1.0`, waited for it to be ready, ran `kubectl rollout undo`, and verified that the restored image exactly matched `health-api:8366119437ad-5`. Rollback-to-ready elapsed **37.987 seconds** in one local trial, followed by HTTP 200 from inside the cluster. Scaling, pod deletion and bad-image recovery were independently verified by the [Project 3 hosted acceptance suite](https://github.com/ShivamSharma317/cloud-monitoring-recovery/actions/runs/47107904347).

Earlier local builds passed testing and scanning but failed deployment because the control plane lost leadership and etcd requests timed out under concurrent monitoring load. Monitoring was paused and leader-election timeouts adjusted before build 5. This is a resource-constrained lab, not a production availability benchmark. The hosted CI duration and VM delivery duration use different environments.

