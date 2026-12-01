<div align="center">
<h1>🛠️ Step-by-Step Build Guide: Enterprise Base Image</h1>
<p> Create a hardened organisational base image that will be inherited by runtime and application images. </p>
</div>

---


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
# docker login -u <YOUR_DOCKERHUB_USERNAME>
```

### Step 4: Create Project Directory & Hardened Dockerfile
```bash
# mkdir -p ~/base-image-factory/{base,python-runtime,java-runtime,orders-api,billing-api}
# cd ~/base-image-factory
# tree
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
	apt-get purge -y --auto-remove && apt-get clean && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

# Fixed UID/GID so volume permissions are predictable across hosts
RUN groupadd -g 10001 appgroup && useradd  -u 10001 -g appgroup -m -s /usr/sbin/nologin appuser && \
    mkdir -p ${APP_HOME} && chown -R appuser:appgroup ${APP_HOME}

# Application working directory
WORKDIR /opt/app

# Non-root execution
USER 10001

# Default startup command
CMD ["/bin/bash"]
```
