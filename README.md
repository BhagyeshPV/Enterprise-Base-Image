<div align="center">

# Enterprise-Base-Image

</div>
 
| | |
|---|---|
| **Module** | Docker |
| **Level** | L2/L3 — Engineer |
| **Role you play** | Platform/Infrastructure Engineer owning the organisation's container base images |
| **Scope** | `Dockerfile.md`, `Docker-commands.md`, `Docker-push.md`, `Docker-commit.md`, `Cloud-AWS`|
| **Refer**| [BASE IMAGE BUILD](https://github.com/BhagyeshPV/Enterprise-Base-Image/blob/main/BASE_IMAGE_BUILD.md) -> [PYTHON RUNTIME BUILD](https://github.com/BhagyeshPV/Enterprise-Base-Image/blob/main/PYTHON-RUNTIME.md) -> [JAVA RUNTIME BUILD](https://github.com/BhagyeshPV/Enterprise-Base-Image/blob/main/JAVA-RUNTIME.md) |
---


## 1. 📌 Business Problem
Every team writes FROM `FROM ubuntu:latest` and reinstalls the same packages, it sets a different timezone, it runs everything as root, and ships images in big size. It will be difficult to track "which images contain the vulnerable library?" because every image is built the same way.

The Platform/Infrastructure team must deliver an internal base-image factory: a small set of golden base images that application teams build FROM, plus the promotion SOP that moves an image from dev → staging → prod without rebuilding it.

## 2. 🎯 Objectives / Purpose 
When engineering teams build Dockerfiles independently using FROM `FROM ubuntu:latest`

- OS hardening
- Security settings
- Non-root execution- Containers run as root by default (high security risk).
- Images become bloated by repeatedly installing packages and leaving apt caches behind.
- There is no metadata (LABEL) to trace which applications are affected when a base OS vulnerability (CVE) is discovered.
- Standard enterprise configuration

Solution: Build an Internal Base-Image Factory with a strict 3-tier inheritance chain (`Base Image → Language Runtime Image → Application Image`) and promote images across environments (`dev → staging → prod`) strictly by re-tagging the exact same image digest—never rebuilding.

The runtime and application images inherit from this base image.

## 3. Image hierarchy

```mermaid
flowchart TD
    U["Ubuntu 26.04 LTS<br/>(Base OS)"]
    B["Enterprise Base Image<br/>(Security Hardening)<br/>(Non-Root User)"]
    P["Python Runtime<br/>(Python3, pip, venv)"]
    J["Java Runtime<br/>(OpenJDK, JRE)"]
    O["Orders_Team<br/>API"]
    BI["Billing_Team<br/>API"]

    U --> B
    B --> P
    B --> J

    P --> O
    J --> BI
```
## 4. Environment Used
| | |
|---|---|
| **OS** | Ubuntu |
| **Docker** | Installed |
| **User** | ubuntu |
| **Working Dir** | `/home/ubuntu`|

## 5. 🛠️ Supported Distributions (In this Project)

* **AWS EC2 Setup**
* **AMI: Ubuntu Server 24.04 / 26.04 LTS**
* **Instance Type: t3.small (2 vCPU, 2 GB RAM)**
* **Docker Hub Auth**
* **SSH Connection**
* **Inbound Security Group Rules: Allow SSH (Port 22) and Custom TCP (Port 8080)**

## 5. 📂 Repository Structure
Repository Structure

Enterprise-Base-Image/
	│
	├── README.md
	├── STEP-01-BASE-IMAGE.md
	├── STEP-02-PYTHON-RUNTIME.md
	├── STEP-03-JAVA-RUNTIME.md
	├── STEP-04-APPLICATION-IMAGES.md
	├── STEP-05-VALIDATION-AND-TROUBLESHOOTING.md
	└── STEP-06-IMAGE-LIFECYCLE-OPERATIONS.md
	├── LICENSE
	│
	├── .gitignore

## ⚠️ <sub>Professional Disclaimer</sub>
<sub><i>This repository is an independently developed portfolio to demonstrate Docker, DevOps, and Platform Engineering concepts.</i></sub>
<sub><i>No proprietary code, confidential information, customer data, or internal documentation from any current or former employer has been used. All examples, configurations, and documentation are generic, tested and validated in nature, and should be reviewed and adapted before use in production environments.</i></sub>

<sub><i>No proprietary information, confidential customer data, or intellectual property has been disclosed..</i></sub>

---


## 👤 Author
**Bhagyesh Prakash Vanarse**  
Senior Infrastructure Consultant | Linux Lead | DevOps  
🔗 [LinkedIn] - https://www.linkedin.com/in/bhagyeshv-devopslinux/
