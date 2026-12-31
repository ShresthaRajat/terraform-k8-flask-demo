# terraform-k8-flask-demo

Two small, separate demos:

1. A Flask app, containerised and deployed to Kubernetes on minikube.
2. A Terraform file that runs nginx and httpd containers on your local Docker.

## What Terraform provisions

Using the `kreuzwerker/docker` provider:

| Container | Image | Host port |
| --- | --- | --- |
| `NGINX` | `nginx:latest` | 8000 |
| `httpd` | `httpd:latest` | 8001 |

It does not create a Kubernetes cluster or deploy the Flask app.

```mermaid
flowchart LR
  subgraph tf[Terraform on local Docker]
    N[nginx :8000]
    H[httpd :8001]
  end
  subgraph mk[minikube]
    S[Service newk8f, LoadBalancer :6000] --> D[Deployment k8fa, 5 replicas, container :80]
  end
  I[docker build k8f] -->|minikube image load| D
```

## Run the Flask app on minikube

```bash
minikube start
docker build -t k8f .
minikube image load k8f
kubectl apply -f deployment.yaml
minikube service newk8f
```

`/` returns a greeting; `/hello/<name>` renders a template. `minikube dashboard` shows the cluster.

Tear down:

```bash
kubectl delete -f deployment.yaml
minikube delete
```

To run it without Kubernetes, `docker compose up --build` serves it on port 80.

## Run the Terraform demo

```bash
terraform init
terraform apply
# http://localhost:8000 and http://localhost:8001
terraform destroy
```

`keep_locally = false`, so destroy also removes the two images.

## CI

`.github/workflows/doctl.yml` builds the image and pushes it to GitHub Container Registry. It needs a
`GHCR_TOKEN` secret. The deployment steps are commented out.
