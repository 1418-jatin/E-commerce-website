# Stylo: Containerized E-commerce Website with a Jenkins CI/CD Pipeline on Kubernetes

A responsive fashion e-commerce storefront (men, women, kids, home and beauty), packaged as a Docker image, built and pushed by a **Jenkins** pipeline, and deployed to **Kubernetes** on AWS EC2.

The website is a single static page. The focus of this project is the **DevOps workflow around it**: containerization, automated build and push, and zero-downtime deployment.

> This is a demo storefront created for learning and portfolio purposes. All brands, products and offers shown are placeholder content.

---

## Architecture

```mermaid
flowchart LR
    A[Developer pushes code to GitHub] --> B[Jenkins pipeline<br/>agent: linux-agent on EC2]
    B --> C[Docker build<br/>nginx:alpine]
    C --> D[Push image to Docker Hub<br/>tags: build number + latest]
    D --> E[Copy manifests to Kubernetes node<br/>via SSH/SCP]
    E --> F[kubectl apply<br/>Deployment + Service]
    F --> G[2 pods running<br/>NodePort 30080]
```

## Tech Stack

| Area | Tool |
| --- | --- |
| Application | HTML5, CSS3, vanilla JavaScript |
| Web server | Nginx (Alpine) |
| Containerization | Docker |
| CI/CD | Jenkins (declarative pipeline) |
| Image registry | Docker Hub |
| Orchestration | Kubernetes (Deployment + Service) |
| Cloud | AWS EC2 (Jenkins agent and Kubernetes node in the same VPC) |
| Source control | Git, GitHub |

## Repository Structure

```
E-commerce-website/
├── index.html            # The website (HTML, CSS and JS in one file)
├── Dockerfile            # Builds the Nginx-based image
├── Jenkinsfile           # CI/CD pipeline definition
└── k8s/
    ├── deployment.yml    # Kubernetes Deployment (2 replicas, rolling update, probes)
    └── service.yml       # Kubernetes Service (NodePort 30080)
```

---

## The Website

**Stylo** is a Myntra-style online fashion store built without any framework.

- **Sticky header** with category navigation, a mega menu for Men and Women, a search bar, and Profile, Wishlist and Bag icons.
- **Hero carousel** with three promotional slides, arrow and dot navigation, and auto-rotation every 4.5 seconds.
- **Homepage sections:** Deal of the Day, Biggest Deals on Top Brands, Coupon Discounts, Shop by Category, a membership banner and Trending Now.
- **10 trending products** generated from a JavaScript array, each with brand, name, rating, price, original price and an automatically calculated discount percentage.
- **Add to bag:** a hover "Add to Bag" button on each product updates the bag counter in the header.
- **Indian pricing:** rupee formatting with Indian digit grouping (for example `₹1,799`).
- **Responsive layout:** CSS Grid and Flexbox with breakpoints at 1100px and 640px.
- **Accessibility:** ARIA labels, visible focus outlines and `prefers-reduced-motion` support.
- **No image files:** products use emoji placeholders, which you can replace with `<img>` tags later.

The bag is a counter only. There is no checkout, backend, search logic or data persistence.

---

## Docker

The `Dockerfile` is intentionally small:

```dockerfile
FROM nginx:alpine
RUN rm -rf /usr/share/nginx/html/*
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

- Uses the lightweight `nginx:alpine` image.
- Removes the default Nginx page and copies in `index.html`.
- Runs Nginx in the foreground so the container stays alive.

### Run locally

```bash
docker build -t stylo-shop .
docker run -d -p 8080:80 --name stylo-shop stylo-shop
```

Open `http://localhost:8080`.

---

## CI/CD Pipeline (Jenkins)

The `Jenkinsfile` defines a declarative pipeline that runs on an EC2 instance registered in Jenkins as an agent with the label `linux-agent`.

| Stage | What it does |
| --- | --- |
| **Checkout** | Pulls the source code from the repository. |
| **Build Docker Image** | Builds the image and tags it with the Jenkins build number and `latest`. |
| **Push to Docker Hub** | Logs in with credentials stored in Jenkins and pushes both tags. |
| **Deploy to Kubernetes** | Replaces the image placeholder in `k8s/deployment.yml` with the new tag, copies both manifests to the Kubernetes node over SSH, runs `kubectl apply`, and waits for the rollout to finish (120 second timeout). |

**Post actions:** logs out of Docker Hub and prunes unused images on the agent. The pipeline uses `timestamps()` for readable logs and `disableConcurrentBuilds()` so two runs never deploy at the same time.

**Credentials** are never stored in the repository. They are kept in the Jenkins credentials store:

- A username and password credential for Docker Hub.
- An SSH private key credential for the Kubernetes node.

---

## Kubernetes

### Deployment (`k8s/deployment.yml`)

| Setting | Value | Why |
| --- | --- | --- |
| Replicas | `2` | Availability if one pod fails |
| Strategy | `RollingUpdate` with `maxUnavailable: 0` and `maxSurge: 1` | Zero-downtime releases: a new pod must be ready before an old one is removed |
| Image | Set by Jenkins at deploy time | Each build deploys its own versioned image |
| Readiness probe | `GET /` on port 80 | Traffic is sent only to healthy pods |
| Liveness probe | `GET /` on port 80 | Unhealthy containers are restarted |
| Resources | Requests `50m` CPU / `64Mi` memory; limits `200m` CPU / `128Mi` memory | Prevents one pod from using too many node resources |

### Service (`k8s/service.yml`)

A `NodePort` service that exposes the app on port `30080` of the Kubernetes node and forwards traffic to port `80` on the pods.

---

## Prerequisites

To reproduce this setup you need:

1. A **Jenkins** server with an agent labeled `linux-agent` that has Docker installed.
2. A **Docker Hub** account and repository.
3. A **Kubernetes** node reachable over SSH from the agent, with `kubectl` configured.
4. Two Jenkins credentials: Docker Hub (username and password) and the SSH private key for the Kubernetes node.
5. Update `IMAGE_REPO` and the Kubernetes node settings at the top of the `Jenkinsfile` to match your environment.
6. A security group that allows access to NodePort `30080`.

## Access the Application

After a successful pipeline run, open:

```
http://<kubernetes-node-public-ip>:30080
```

Check the deployment from the Kubernetes node:

```bash
kubectl get pods,svc -l app=stylo-shop
kubectl rollout status deployment/stylo-shop
```

---

## Skills Demonstrated

- Writing a minimal **Dockerfile** for a static site.
- Building a **declarative Jenkins pipeline** with agents, credentials and post actions.
- Versioning images with build numbers and publishing them to a registry.
- Deploying to **Kubernetes** with rolling updates, probes and resource limits.
- Securing credentials through the Jenkins credentials store instead of hard-coding them.
- Working with **AWS EC2** instances for the CI agent and the Kubernetes node.

## Future Improvements

- Add a custom `nginx.conf` with gzip, caching headers and a dedicated `/healthz` endpoint for the probes.
- Pin the Nginx image to a specific version and add a Docker `HEALTHCHECK`.
- Trigger builds automatically with a GitHub webhook.
- Use an Ingress controller with a domain name and HTTPS instead of NodePort.
- Add a Horizontal Pod Autoscaler (HPA).
- Scan the image for vulnerabilities (for example with Trivy) before pushing.
- Verify SSH host keys instead of disabling host checking in the pipeline.
- Provision the AWS infrastructure with Terraform and configure servers with Ansible.
- Add monitoring with Prometheus and Grafana.
- Package the manifests as a Helm chart.

## Author

**Jatin Bisht**
GitHub: [@1418-jatin](https://github.com/1418-jatin)
