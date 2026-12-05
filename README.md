# DevSecOps Pipeline with Trivy and GitHub Actions

A Flask app with a Dockerfile and a Helm chart, protected by a GitHub Actions security pipeline that scans every push and pull request with Trivy.

## What the pipeline does

The workflow in `.github/workflows/security.yaml` runs two jobs:

- **Scan repo:** a Trivy filesystem scan for vulnerable dependencies, secrets and misconfigurations in the Dockerfile and the Helm chart.
- **Scan container image:** builds the Flask image and scans it for HIGH and CRITICAL vulnerabilities.

The Trivy action is pinned to a full commit SHA (v0.36.0) instead of a version tag, so the pipeline always runs exactly the code I reviewed.

## What the scan caught

The first repo scan failed on `charts/flask-app/templates/deployment.yaml` with 3 HIGH findings:

- **KSV-0014:** the container should set `readOnlyRootFilesystem: true`.
- **KSV-0118 (twice):** the container and the pod were using the default security context, which allows root.

The dependencies and the Dockerfile were clean, and no secrets were found.

## The fix

![GitHub Actions runs: the earlier run failed on the Helm findings, and the run after the fix passed](docs/images/pipeline-fail-then-pass.png)

I added a `securityContext` to the Deployment:

- Pod level: `runAsNonRoot`, a numeric user and group ID, and the `RuntimeDefault` seccomp profile.
- Container level: `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, and all Linux capabilities dropped.
- A writable `emptyDir` volume mounted at `/tmp`, because gunicorn needs somewhere to write once the root filesystem is read-only.

After the change, the repo scan passed.

## Run the scan locally

    docker run --rm -v "$PWD":/src aquasec/trivy:latest fs --scanners vuln,secret,misconfig --severity HIGH,CRITICAL /src

## What I learned

A failing security scan is the pipeline doing its job. Reading the finding, fixing the cause and watching the run go from failed to passed is the point of the exercise.
