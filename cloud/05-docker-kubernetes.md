# 5. Docker and Kubernetes — Detailed Notes

## 5.1 Why containers?

A container packages an application and its runtime dependencies into an isolated process environment. Containers share the host operating system kernel, unlike traditional full virtual machines. This makes them relatively lightweight, but containers are not a complete security boundary by themselves.

A container image is a packaged, versioned filesystem and configuration. A running container is an instance created from an image.

## 5.2 Docker concepts

- Dockerfile: instructions used to build an image.
- Image: immutable layers and metadata used to create containers.
- Container: running or stopped instance of an image.
- Registry: stores and distributes images.
- Volume: persistent or shared data mount.
- Network: connectivity between containers and external endpoints.
- Compose: declarative way to run multi-container applications for local development and testing.

Common commands:
- docker version — inspect installed client and server versions.
- docker images — list local images.
- docker ps -a — list containers.
- docker build -t sample-api:1.0 . — build an image.
- docker run --rm -p 8000:8000 sample-api:1.0 — run and publish a port.
- docker logs CONTAINER — inspect logs.
- docker exec -it CONTAINER sh — open a shell in a running container.
- docker stop CONTAINER — stop a container.
- docker compose up --build — build and start a Compose application.
- docker compose down — stop and remove Compose resources.

## 5.3 Writing a safer Dockerfile

Good practices:
- Use a small, maintained base image appropriate to the application.
- Pin versions and use reproducible dependency installation.
- Use multi-stage builds to keep runtime images smaller.
- Run as a non-root user where possible.
- Do not copy credentials into the image.
- Add a .dockerignore file.
- Scan images and dependencies.
- Avoid unnecessary packages and privileges.
- Define health checks where supported by the platform.

Never assume that a container image is secure just because it builds successfully.

## 5.4 Kubernetes architecture

Kubernetes orchestrates containers across a cluster.

Control plane responsibilities include API access, scheduling and cluster state management. Worker nodes run workloads. Managed Kubernetes services operate some or most of the control-plane infrastructure for the customer.

Key objects:
- Pod: smallest deployable workload unit; may contain one or more closely related containers.
- Deployment: manages desired replicas and rolling updates for stateless workloads.
- ReplicaSet: maintains a target number of Pod replicas.
- Service: stable network endpoint for a set of Pods.
- Ingress: HTTP/HTTPS routing into a cluster, when paired with an ingress controller.
- ConfigMap: non-secret configuration.
- Secret: sensitive configuration object; secure storage and encryption depend on cluster configuration and provider controls.
- Namespace: logical partition within a cluster.
- PersistentVolume and PersistentVolumeClaim: storage abstractions.
- Job and CronJob: run finite or scheduled tasks.

## 5.5 Health checks and scaling

- Startup probe: determines whether an application has started.
- Readiness probe: determines whether a Pod should receive traffic.
- Liveness probe: detects a container that should be restarted.
- Horizontal Pod Autoscaler: adjusts replica count based on configured metrics.
- Requests and limits: guide scheduling and constrain resource use.

Incorrect probes can cause healthy services to restart or receive traffic too early. Configure them based on real application startup and health behaviour.

## 5.6 Kubernetes security

Use RBAC with least privilege, restrict network paths, avoid privileged containers, use trusted image sources, rotate credentials, apply resource quotas and keep cluster components patched. Separate environments where isolation requirements justify it.

## 5.7 Practical progression

1. Containerize a simple API.
2. Run the API and a database using Docker Compose.
3. Add a persistent volume and environment-based configuration.
4. Build a Kubernetes Deployment and Service.
5. Add readiness and liveness probes.
6. Configure resource requests and limits.
7. Add ingress and TLS using a suitable controller and certificate process.
8. Document how to update and roll back the deployment.

## 5.8 Questions

1. How is a container different from a virtual machine?
2. What is the difference between an image and a container?
3. Why should containers avoid running as root?
4. What problem does a Kubernetes Service solve?
5. How do readiness and liveness probes differ?
6. Why should secrets not be baked into an image?
7. What is the purpose of resource requests and limits?

## Official references

- [Docker documentation](https://docs.docker.com/)
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes tasks](https://kubernetes.io/docs/tasks/)
