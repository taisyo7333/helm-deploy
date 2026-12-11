# helm-deploy

Helm chart for an OpenShift Deployment, Service, and Route.

The container image is `quay.io/nginx/nginx-unprivileged:1.27`. The container port is 8080.

OpenShift Pipelines installs this chart with `helm upgrade --install`. A push to `main` runs `.tekton/helm-deploy.yaml` again. The Route host is assigned by OpenShift.

