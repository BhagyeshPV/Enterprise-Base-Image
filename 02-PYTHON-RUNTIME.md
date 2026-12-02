
<div align="center">
<h1>Python Runtime Image Factory</h1>
Create a reusable Python Runtime image derived from the Enterprise Base Image.
</div>

## 📋 Prerequisites
```bash
Verify Base Image exists
# docker images | grep enterprise-base

Navigate to Runtime Directory
# cd ~/base-image-factory/python-runtime
# pwd
```

### Step 1: Create Dockerfile under `python-runtime` folder
```bash
# cd ~/base-image-factory/python-runtime
# nano Dockerfile
```
```bash
# -----------------------------------------------------------------------------
# Enterprise Python Runtime Image
# -----------------------------------------------------------------------------

FROM enterprise-base:1.0.0-rc1

USER root

ARG RUNTIME_VERSION=1.0.0

LABEL org.opencontainers.image.title="python-runtime" \
      org.opencontainers.image.description="Enterprise Python Runtime Image" \
      org.opencontainers.image.version="${RUNTIME_VERSION}" \
      org.opencontainers.image.vendor="Platform Engineering" \
      org.opencontainers.image.base.name="enterprise-base:1.0.0-rc1"

RUN apt-get update && \
    apt-get install -y --no-install-recommends python3 python3-pip python3-venv && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

RUN python3 -m venv /opt/venv

ENV PATH="/opt/venv/bin:$PATH"

RUN pip install --no-cache-dir --upgrade pip

RUN chown -R appuser:appgroup /opt/venv

WORKDIR /opt/app

USER appuser

CMD ["python3","--version"]
```

### Step 2: Build & Validate the Image

Build
```bash
# cd ~/base-image-factory/python-runtime
# docker build --build-arg RUNTIME_VERSION=1.0.0 -t enterprise-python-runtime:1.0.0-rc1 .
```
<img width="750" height="300" alt="image" src="https://github.com/user-attachments/assets/36f7b018-b75c-4296-b697-aeb5ac4bb534" />

Verify / Validate 
```bash

Verify Image Creation: 
# docker images | grep enterprise-python-runtime

Verify User, User Details:
# docker run --rm enterprise-python-runtime:1.0.0-rc1 whoami
# docker run --rm enterprise-python-runtime:1.0.0-rc1 id

Verify Python & pip:
# docker run --rm enterprise-python-runtime:1.0.0-rc1 python3 --version
# docker run --rm enterprise-python-runtime:1.0.0-rc1 pip --version

Verify Virtual Environment:
# docker run --rm enterprise-python-runtime:1.0.0-rc1 ls -ld /opt/venv
# docker run --rm enterprise-python-runtime:1.0.0-rc1 pwd

Verify Application Directory Write Access: 
# docker run --rm enterprise-python-runtime:1.0.0-rc1 sh -c 'touch /opt/app/testfile && echo PASS'

OCI Metadata Validation: 
# docker inspect enterprise-python-runtime:1.0.0-rc1 --format '{{json .Config.Labels}}'
OR 
# docker inspect enterprise-python-runtime:1.0.0-rc1 | jq '.[0].Config | {User, WorkingDir, Env, Labels}'

Layer Inheritance (History) Validation:
# docker history enterprise-python-runtime:1.0.0-rc1
```
<img width="979" height="194" alt="image" src="https://github.com/user-attachments/assets/59fc149b-629e-4a20-84a9-357e149a4dad" />


| | |
|---|---|
| **Next Refer**| [JAVA RUNTIME BUILD](https://github.com/BhagyeshPV/Enterprise-Base-Image/blob/main/03-JAVA-RUNTIME.md) |
| **Previous Refer**| [BASE IMAGE BUILD](https://github.com/BhagyeshPV/Enterprise-Base-Image/blob/main/01-BASE_IMAGE_BUILD.md) |
---
