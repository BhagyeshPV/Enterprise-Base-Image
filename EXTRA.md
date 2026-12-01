1. Common Issues, Errors & Fixes
2. Interview Talking Points


## 1. Common Issues, Errors & Fixes
```bash
Issue 1: Base Image Not Found

Error - 
  pull access denied for enterprise-base
  repository does not exist
Cause - 
	Base image not built before building runtime image.

Verify -
	# docker images | grep enterprise-base

Fix -
Build the Base Image first:

	# cd ~/base-image-factory/base
 	# docker build --build-arg BUILD_DATE="$(date -u +%Y-%m-%dT%H:%M:%SZ)" --build-arg BASE_VERSION=1.0.0 -t enterprise-base:1.0.0-rc1 .
```

Issue 2: Ubuntu Image Not Found
Error
Plain Text
manifest for ubuntu:26.04 not found
Cause

Invalid Ubuntu version.

Fix

Use:

Dockerfile
FROM ubuntu:24.04
Issue 3: Permission Denied During Runtime
Error
Plain Text
Permission denied

when writing under:

Plain Text
/opt/app
Cause

Ownership not assigned.

Fix
Dockerfile
RUN chown -R appuser:appgroup /opt/app

Verify:

Shell
docker run --rm enterprise-base:1.0.0-rc1 \
ls -ld /opt/app
 
Issue 4: Cannot Create Virtual Environment
Error
Plain Text
Permission denied: /opt/venv
Cause

Venv is being created as non-root.

Fix

Create venv while running as:

Dockerfile
USER root
 
RUN python3 -m venv /opt/venv

Switch afterwards:

Dockerfile
USER appuser
Issue 5: Flask Module Missing
Error
Plain Text
ModuleNotFoundError: No module named 'flask'
Cause

Requirements not installed.

Fix
Dockerfile
COPY requirements.txt .
 
RUN pip install -r requirements.txt

Verify:

Shell
docker run --rm orders-api:1.0.0 pip list
 
Issue 6: Container Exits Immediately
Error
Plain Text
Exited (0)
Cause

No foreground process.

Fix

Verify CMD:

Dockerfile
CMD ["python3","app.py"]
Issue 7: Port Already Allocated
Error
Plain Text
Bind for 0.0.0.0:8080 failed
Cause

Port already in use.

Verify
Shell
docker ps

or

Shell
sudo ss -tulpn | grep 8080
 
Fix

Use another port:

Shell
docker run -p 8081:8080 orders-api:1.0.0
Issue 8: Docker Hub Push Failed
Error
Plain Text
requested access to the resource is denied
Cause

Not logged in.

Fix
Shell
docker login -u <dockerhub-user>

Verify:

Shell
docker info | grep Username
Issue 9: OCI Labels Missing
Verify
Shell
docker inspect enterprise-base:1.0.0-rc1 \
| jq '.[0].Config.Labels'
 
Fix

Add LABEL section:

Dockerfile
LABEL org.opencontainers.image.title="enterprise-base"
Issue 10: Non-Root Validation Failed
Verify
Shell
docker run --rm enterprise-base:1.0.0-rc1 whoami

Expected:

Plain Text
appuser
Fix

Add:

Dockerfile
USER appuser

----------------------------------------------------------------------------------------------------------

Q1. What problem does this project solve?
Answer

This project demonstrates an Enterprise Image Factory pattern where a hardened base image is created once and reused by runtime images such as Python and Java. Application images are then built on top of those runtimes. This approach improves standardisation, security, maintainability, and patch management.

Q2. Why did you create a Base Image?
Answer

Instead of repeatedly installing common packages and security controls in every image, I created a reusable base image containing enterprise standards such as OCI metadata, common utilities, timezone configuration, and non-root execution.

Q3. Why did you use OCI Labels?
Answer

OCI labels provide image metadata such as version, vendor, source repository, and parent image information. This improves governance, inventory management, traceability, and auditability.

Example:

Dockerfile
LABEL org.opencontainers.image.version="1.0.0"
Q4. Why run containers as non-root?
Answer

Running containers as root increases security risk. I created an application user called appuser with fixed UID 10001 and configured all runtime and application images to run as that user.

Verification:

Shell
docker run --rm image_name whoami
Q5. Why create Python Runtime and Java Runtime separately?
Answer

Runtime segregation reduces image size and enforces separation of responsibilities. Python applications consume the Python Runtime image while Java applications consume the Java Runtime image.

Q6. What is the advantage of image layering?
Answer

Docker layers are cached and reusable. Multiple images can share common layers, reducing build time, network transfer, and storage consumption.

Q7. What is image promotion?
Answer

Promotion means moving the exact same image through Dev, Stage, and Production using tags instead of rebuilding.

Example:

Shell
docker tag enterprise-base:1.0.0-rc1 enterprise-base:prod

This ensures artifact immutability.

Q8. What is monthly patching?
Answer

Base images are rebuilt periodically to pick up operating system security fixes. A new version is released, such as 1.0.1, and dependent runtime images are rebuilt against the updated base image.

Q9. How did you verify image inheritance?
Answer

Using:

Shell
docker history enterprise-python-runtime:1.0.0

This shows:

Plain Text
ubuntu:24.04
│
▼
enterprise-base
│
▼
enterprise-python-runtime
Q10. How do you identify which images use a specific base image?
Answer

I used OCI metadata and image inspection.

Example:

Shell
docker inspect image_name

and a shell script:

Shell
inventory.sh

that lists image lineage using OCI labels.

Q11. Why did you use a fixed UID (10001)?
Answer

Fixed UIDs provide predictable file and volume ownership across different hosts, Docker engines, and Kubernetes clusters.

Q12. What DevOps concepts does this project demonstrate?
Answer
Plain Text
Docker Image Layering
Container Security
OCI Metadata
Platform Engineering
Image Factory Pattern
Artifact Promotion
Patch Management
Image Governance
Registry Management
Runtime Standardisation
⭐ Strong Interview Summary (1-Minute Answer)

This project demonstrates an enterprise-style Docker Image Factory. I created a hardened Ubuntu-based image with OCI metadata and non-root execution. On top of that, I built reusable Python and Java runtime images and then packaged application images such as Orders API and Billing API. I implemented validation, security checks, image inventory, image promotion, patch management, and cleanup procedures. The project follows Platform Engineering best practices and demonstrates governance, traceability, and standardisation across the container lifecycle.
