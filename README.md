# DevSecOps Pipeline with Trivy and GitHub Actions

A small Flask application packaged as a Docker image, scanned with Trivy in GitHub Actions, and accompanied by a Helm chart for Kubernetes deployment.

## Project status

The GitHub Actions workflow currently performs filesystem and container-image scans. The image is built for CI scanning; the workflow does not publish it to a container registry or deploy it. A previous image scan reported a high-severity `libzstd1` finding (CVE-2026-124851). The Dockerfile now updates Debian packages during the image build; rerun the workflow and inspect the new Trivy output to verify the finding is resolved. The filesystem scan also needs to be checked in the latest run.

## Build and run locally

```bash
docker build -t flask-app:ci ./app
docker run --rm -p 8080:8080 flask-app:ci
```

Check the application and health endpoint:

```bash
curl http://localhost:8080/
curl http://localhost:8080/health
```

## Run security scans locally

Install Docker and [Trivy](https://trivy.dev/latest/getting-started/installation/) first, then run:

```bash
trivy fs --scanners vuln,secret,misconfig --severity HIGH,CRITICAL .
trivy image --severity HIGH,CRITICAL --ignore-unfixed flask-app:ci
```

The CI workflow fails on high- or critical-severity findings. Review findings and apply fixes rather than disabling the gate.

## Deploy with Helm

The chart is in `charts/flask-app`. Build the image and make it available to your Kubernetes cluster before installing the chart. For a local kind cluster, load the image with `kind load docker-image flask-app:ci` and set the chart image tag to `ci`, for example:

```bash
helm upgrade --install flask-app ./charts/flask-app \
  --set image.repository=flask-app \
  --set image.tag=ci
```

The chart exposes the app through a NodePort service (default port `30080`).

## CI workflow

The `Security` workflow runs on pushes to `main` and pull requests. It scans repository files and builds/scans the container image. At present, it does not push an image to GHCR or perform a cluster deployment.
