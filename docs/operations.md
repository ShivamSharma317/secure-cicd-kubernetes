# Operating the local portfolio

These projects use local containers and Kubernetes. The AWS Terraform module is mock-tested only; no AWS infrastructure was provisioned.

## How the tools fit together

Terraform records infrastructure resources and compares the desired configuration with its state. Ansible configures software and permissions inside a server. A second Ansible run with zero changes demonstrates idempotency.

Docker packages the API and its dependencies as an image. Kubernetes runs replicas of that image, replaces failed pods and routes traffic through a Service. kind runs the Kubernetes nodes in Docker containers.

GitHub Actions provides continuous integration: tests and vulnerability checks on changes. Jenkins provides local continuous delivery: it repeats the checks, creates a unique image tag and deploys to the lab. A passing scan describes the image and vulnerability database at that moment; it is not a permanent guarantee.

Readiness probes decide whether a pod should receive traffic. Liveness probes decide whether a container needs restarting. Prometheus alerts describe sustained conditions across the system. Grafana displays Prometheus measurements; Alertmanager routes alert notifications.

## Useful diagnosis commands

Run commands from Ubuntu, in the relevant repository.

- `df -h` shows free disk space. `free -h` shows memory. Check both before starting the stack.
- `docker ps` lists running containers. `docker logs NAME` shows a container's output.
- `kubectl config current-context` must show `kind-devops-lab` before lab changes.
- `kubectl get pods,svc,deploy` compares ready pods, traffic routing and desired replicas.
- `kubectl describe pod NAME` explains scheduling, image download and probe failures.
- `kubectl logs NAME --tail=100` reads bounded application output. Review it before sharing.
- `kubectl get events --sort-by=.metadata.creationTimestamp` shows recent cluster events.
- `kubectl rollout history deployment/health-api` lists deployment revisions.
- `kubectl rollout undo deployment/health-api` restores the previous pod template. Follow it with `kubectl rollout status deployment/health-api` and an HTTP check.
- `ss -ltn` shows listening TCP ports. `curl --max-time 5 -i URL` tests an HTTP connection and response.

DNS turns names into addresses. TCP connects an address and port. A connection refusal usually means no listener or an explicit rejection; an HTTP 500 means a server accepted the connection but failed the request. SSH provides encrypted remote access; private keys stay outside Git.

## Local VM used for final verification

A dedicated Ubuntu 24.04 VM on F: isolates the Kubernetes and Jenkins lab from Docker Desktop storage pressure. It has four virtual CPUs and 5.5 GiB RAM. This nested VM was substantially slower than the hosted runner. Concurrent image builds and monitoring startup caused control-plane timeouts; run setup stages sequentially. Results from hosted runners and this VM must be reported separately.

From the WSL root account, `/root/.portfolio-vm/ssh` connects to the private VM. Its project copies are under `/home/portfolio/repos`. The Jenkins controller is authenticated and bound to VM loopback port 18088, with a separate trusted agent. Credentials remain outside the repositories. This helper is specific to this computer, not a prerequisite for reproducing the repositories on native Linux.

## Stop and clean up

Stop foreground port-forwards with Ctrl+C. Save evidence before removing the shared cluster.

In Project 3, `helm uninstall monitoring -n monitoring --kube-context kind-devops-lab` removes the Helm release. The project's receiver, rules, ServiceMonitor and ConfigMaps are separately managed; inspect and remove those exact resources if retaining the cluster. Inspect retained storage and CRDs rather than deleting shared resources indiscriminately.

When both Kubernetes projects are no longer needed, `kind delete cluster --name devops-lab` removes the dedicated lab cluster and its workloads. Stop the dedicated Jenkins controller and agent processes when idle. Do not stop unrelated Java processes.

In Project 1, use `terraform -chdir=terraform-local plan -destroy` to review owned local resources, then `terraform -chdir=terraform-local destroy` when ready. Check the README for the actual module path before running. Never run the AWS apply command without separately approving cost and credentials.


### Nested-VM controller timeouts

The local controller logs reported `leaderelection lost/stopped`. For this single-node lab, controller-manager and scheduler leader-election settings were increased to a 90-second lease, 60-second renewal deadline and 10-second retry period. This accommodates latency but delays leader failure detection; it is a lab workaround, not a production performance fix. See the [official controller flag reference](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-controller-manager/).
