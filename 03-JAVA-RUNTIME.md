
<div align="center">
<h1>Enterprise Java Runtime Image</h1>
Build a reusable Java Runtime image on top of the Enterprise Base Image..
</div>

## 📋 Prerequisites
```bash
Verify Base Image exists
# docker images | grep enterprise-base

Navigate to Runtime Directory
# cd ~/base-image-factory/java-runtime
# pwd
```
### Step 1: Create Dockerfile under `java-runtime` folder
```bash
# cd ~/base-image-factory/java-runtime
# nano Dockerfile
```
```bash
# -----------------------------------------------------------------------------
# Enterprise Java Runtime Image
# -----------------------------------------------------------------------------

FROM enterprise-base:1.0.0-rc1

USER root

ARG RUNTIME_VERSION=1.0.0

LABEL org.opencontainers.image.title="java-runtime" \
      org.opencontainers.image.description="Enterprise Java Runtime Image" \
      org.opencontainers.image.version="${RUNTIME_VERSION}" \
      org.opencontainers.image.vendor="Platform Engineering" \
      org.opencontainers.image.base.name="enterprise-base:1.0.0-rc1"

RUN apt-get update && apt-get install -y --no-install-recommends openjdk-21-jre && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

WORKDIR /opt/app

USER appuser

CMD ["java","-version"]
```

### Step 2: Build & Validate the Image

Build
```bash
# cd ~/base-image-factory/java-runtime
# docker build --build-arg RUNTIME_VERSION=1.0.0 -t enterprise-java-runtime:1.0.0-rc1 .
```

<img width="725" height="350" alt="image" src="https://github.com/user-attachments/assets/12a31391-5ca1-42ba-9375-7b03d5866611" />

Verify / Validate 
```bash

Verify Image Creation: 
# docker images | grep enterprise-java-runtime

Verify User, User Details:
# docker run --rm enterprise-java-runtime:1.0.0-rc1 whoami
# docker run --rm enterprise-java-runtime:1.0.0-rc1 id

Verify Python & pip version:
# docker run --rm enterprise-java-runtime:1.0.0-rc1 java -version

Verify Virtual Environment:
# docker run --rm enterprise-java-runtime:1.0.0-rc1 pwd

OCI Metadata Validation:
# docker inspect enterprise-java-runtime:1.0.0-rc1 | jq '.[0].Config | {User, WorkingDir, Env, Labels}'
OR 
# docker inspect enterprise-java-runtime:1.0.0-rc1  --format '{{json .Config.Labels}}'

Layer Inheritance (History) Validation:
# docker history enterprise-java-runtime:1.0.0-rc1
```
<img width="1110" height="237" alt="image" src="https://github.com/user-attachments/assets/3c1606af-4bd7-4afe-b833-b7794e22f869" />
<img width="1200" height="100" alt="image" src="https://github.com/user-attachments/assets/394d4bef-335f-4e10-9845-4631cf481f62" />



| | |
|---|---|
| **Next Refer**| [APPLICATION IMAGE](https://github.com/BhagyeshPV/Enterprise-Base-Image/blob/main/04-APPLICATION-IMAGES.md) |
| **Previous Refer**| [BASE IMAGE BUILD](https://github.com/BhagyeshPV/Enterprise-Base-Image/blob/main/01-BASE_IMAGE_BUILD.md) OR [PYTHON RUNTIME](https://github.com/BhagyeshPV/Enterprise-Base-Image/blob/main/02-PYTHON-RUNTIME.md) |
---
