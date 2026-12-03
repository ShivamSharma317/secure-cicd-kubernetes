# Progress

- [x] FastAPI instrumentation and six passing tests with 100% application statement coverage.
- [x] Pinned multi-stage runtime image, non-root HTTP service and measured image size.
- [x] Kubernetes manifests, guarded deployment script, hosted CI and authenticated local Jenkins pipeline.
- [x] Hosted CI rejected 59 HIGH findings; the remediated image passed with zero HIGH/CRITICAL findings. An intentional test failure stopped a separate run.
- [x] Jenkins build 5 built, scanned and deployed a unique tag, then passed its HTTP smoke test.
- [x] Hosted scaling, pod replacement and failed-image recovery; local explicit revision rollback in 37.987 seconds followed by HTTP 200.
- [x] Documented setup, security decisions, troubleshooting, cleanup, evidence and local resource limitations.
