# Jenkins and Helm Deployment Demo

A learning project that connects a Jenkins pipeline with a Helm chart to practise automated Kubernetes release updates.

## Repository contents

- `webapp/` — Helm chart.
- `Jenkinsfile` — pipeline definition.
- `image/` — screenshots documenting configuration and example runs.

## Prerequisites

Jenkins, Git, Docker, Helm, `kubectl`, and access to a disposable Kubernetes cluster. Configure credentials and cluster access in Jenkins using its credential store.

## Review before running

Read the `Jenkinsfile` and chart values to confirm the commands, image reference, namespace, and cluster context. Validate the chart locally with:

```bash
helm lint ./webapp
helm template webapp ./webapp
```

Run the pipeline only against a test cluster. Do not store kubeconfig files, registry tokens, or cloud credentials in the repository.

## Project context

A hands-on CI/CD learning project. The included screenshots document the exercise; they do not establish production use.
