<div align="center">
<h1>🛠️ Step-by-Step Build Guide: Enterprise Base Image</h1>
<p> Create a hardened organisational base image that will be inherited by runtime and application images. </p>
</div>



## 📋 Prerequisites & Quick Setup

- Host: AWS EC2 Ubuntu Server (24.04 or 26.04 LTS, e.g., t3.small) or a local Linux system with Docker.
- AWS Security Group: Allow inbound SSH (Port 22).
- Registry: Active Docker Hub account (note your Docker Hub Username, not email).

---

### Step 1: Connect via SSH

I - Windows PowerShell (.pem permission fix) - [ This is Optional ]
```bash
# icacls "C:\path\to\key.pem" /inheritance:r
# icacls "C:\path\to\key.pem" /grant:r "$($env:USERNAME):(R)"
# ssh -i "C:\path\to\key.pem" ubuntu@<EC2-PUBLIC-IP>
```
<img width="800" height="175" alt="image" src="https://github.com/user-attachments/assets/bc52a959-760d-4560-b018-9601bfacd655" />

II - Linux / macOS
```bash
# chmod 400 /path/to/key.pem
# ssh -i /path/to/key.pem ubuntu@<EC2-PUBLIC-IP>
```
### Step 2: Install Docker & Tools
```bash
# sudo apt-get update && sudo apt-get install -y docker.io jq tree
# sudo usermod -aG docker $USER && newgrp docker
# docker --version
```
### Step 3: Authenticate to Docker Hub (Enter your Docker Hub password or Personal Access Token when prompted).
```bash

Verify Docker

# docker --version
# docker info | grep -i root
# docker info | grep Username

# docker login -u <YOUR_DOCKERHUB_USERNAME>

```
<img width="800" height="200" alt="image" src="https://github.com/user-attachments/assets/b5215bd2-f761-46eb-8476-bb7f0df5197f" />

### Step 4: Create Project Directory & Hardened Dockerfile
```bash
# mkdir -p ~/base-image-factory/{base,python-runtime,java-runtime,orders-api,billing-api}
# cd ~/base-image-factory
# tree ~/base-image-factory
```

Create Base Dockerfile
```bash
# cd ~/base-image-factory/base
# nano Dockerfile
```

```bash
# -----------------------------------------------------------------------------
# Enterprise Hardened Base Image
# -----------------------------------------------------------------------------

FROM ubuntu:26.04

# Build arguments

ARG BASE_VERSION=1.0.0
ARG BUILD_DATE

# OCI Metadata
LABEL org.opencontainers.image.title="Base-Image" \
      org.opencontainers.image.description="Enterprise Hardened Base Image" \
      org.opencontainers.image.version="${BASE_VERSION}" \
      org.opencontainers.image.created="${BUILD_DATE}" \
      org.opencontainers.image.vendor="Platform Engineering" \
      org.opencontainers.image.base.name="ubuntu:26.04" \
      org.opencontainers.image.source="https://github.com/BhagyeshPV/base-image-factory"

# Environment variables
ENV DEBIAN_FRONTEND=noninteractive TZ=Asia/Kolkata LANG=C.UTF-8 APP_HOME=/opt/app

# Install minimal packages One cleaned layer: CA certs, timezone, minimal tooling
RUN apt-get update && apt-get upgrade -y && \
	apt-get install -y --no-install-recommends ca-certificates tzdata curl wget && \
	ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone && \ 
	apt-get clean && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

# Fixed UID/GID so volume permissions are predictable across hosts
RUN groupadd -g 10001 appgroup && useradd  -u 10001 -g appgroup -m -s /usr/sbin/nologin appuser && \
    mkdir -p ${APP_HOME} && chown -R appuser:appgroup ${APP_HOME}

# Application working directory
WORKDIR /opt/app

# Non-root execution


USER appuser

# Default startup command
CMD ["/bin/bash"]
```
```bash
# cat Dockerfile
```
### Step 5: Build & Validate the Image

Build
```bash
# docker build --build-arg BUILD_DATE="$(date -u +%Y-%m-%dT%H:%M:%SZ)" --build-arg BASE_VERSION=1.0.0 -t enterprise-base:1.0.0-rc1 .
OR
# docker build \
	--build-arg BUILD_DATE="$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
	--build-arg BASE_VERSION="1.0.0" \
	-t enterprise-base:1.0.0-rc1 \
	.
# docker images enterprise-base
```
<img width="500" height="100" alt="image" src="https://github.com/user-attachments/assets/e6480286-87ab-4b5a-bdf7-32dbae9f6c71" />



Security & Compliance Verification Suite
```bash
Test 1: Non-root UID check (Expected: uid=10001(appuser))
# docker run --rm enterprise-base:1.0.0-rc1 id

Test 2: Verify /etc immutability for non-root
# docker run --rm enterprise-base:1.0.0-rc1 sh -c 'touch /etc/test 2>&1 || echo "PASS: Write to /etc denied"'

Test 3: Verify /opt/app writability
# docker run --rm enterprise-base:1.0.0-rc1 sh -c 'touch /opt/app/health.tmp && rm /opt/app/health.tmp && echo "PASS: /opt/app writable"'

Test 4: Timezone check
# docker run --rm enterprise-base:1.0.0-rc1 date

Test 5: Outbound HTTPS check
# docker run --rm enterprise-base:1.0.0-rc1 sh -c 'curl -sI https://google.com | head -1'

Test 6: Inspect OCI labels and layer history
# docker inspect enterprise-base:1.0.0-rc1 | jq '.[0].Config | {User, WorkingDir, Env, Labels}'
# docker history enterprise-base:1.0.0-rc1
# docker inspect enterprise-base:1.0.0-rc1 --format '{{json .Config.Labels}}'

Test 7: Verify Image Size - Verify image optimisation and cleanup.
# docker images enterprise-base

Test 8: 
# docker image ls
# docker history <image name>

```
<img width="500" height="100" alt="image" src="https://github.com/user-attachments/assets/4bcc8e91-46c4-4770-bf63-6a7099fe6e9b" />

<img width="750" height="100" alt="image" src="https://github.com/user-attachments/assets/0ec2d058-77d8-4edd-ba90-c7361b578f74" />

<img width="1161" height="415" alt="image" src="https://github.com/user-attachments/assets/3b67fc28-60b4-4f70-8c68-90d8249b6eff" />

| | |
|---|---|
| **Next Refer**| [PYTHON RUNTIME BUILD](https://github.com/BhagyeshPV/Enterprise-Base-Image/blob/main/02-PYTHON-RUNTIME.md) |
| **Previous Refer**| [README](https://github.com/BhagyeshPV/Enterprise-Base-Image/blob/main/README.md) |
---
