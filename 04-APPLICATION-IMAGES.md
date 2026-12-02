<div align="center">
<h1>Building Application Images</h1>
Create application-specific images from runtime images.
</div>

## 📋 Prerequisites
```bash
Verify Base Image exists
# docker images | grep enterprise-base

Navigate to Runtime Directory
# cd ~/base-image-factory/orders-api
# pwd
```

### Step 1: Create app.py under `orders-api` folder
```bash
# cd ~/base-image-factory/orders-api
# nano app.py
```
```bash
# -----------------------------------------------------------------------------
# Flask file
# -----------------------------------------------------------------------------

from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return {
        "application": "orders-api",
        "version": "1.0.0",
        "status": "UP"
    }

@app.route("/health")
def health():
    return {
        "status": "UP"
    }

app.run(host="0.0.0.0", port=8080)
```

### Step 2: Create Requirements File under `orders-api` folder
```bash
# cd ~/base-image-factory/orders-api
# nano requirements.txt
```
```bash
flask
```
### Step 3: Create Dockerfile File under `orders-api` folder
```bash
# cd ~/base-image-factory/orders-api
# nano Dockerfile
```
```bash
FROM enterprise-python-runtime:1.0.0-rc1

COPY requirements.txt .

USER root

RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

RUN chown -R appuser:appgroup /opt/app

USER appuser

EXPOSE 8080

CMD ["python3","app.py"]
```
### Step 4: Build & Validate the Image
Build
```bash
# cd ~/base-image-factory/orders-api
# ls
Dockerfile  app.py  requirements.txt
# docker build -t orders-api:1.0.0 .
```
<img width="965" height="506" alt="image" src="https://github.com/user-attachments/assets/8b950bde-8da2-408f-866c-28e2661fd3fb" />


Verify / Validate 
```bash

Verify Image Creation: 
# docker images | grep orders-api
```
<img width="850" height="80" alt="image" src="https://github.com/user-attachments/assets/1278d7bb-3004-4b05-8ff1-d0cacb249876" />

### Step 5: Billing API (Java)
Create Dockerfile File under `billing-api` folder
```bash
# cd ~/base-image-factory/billing-api
# nano Dockerfile
```
```bash
FROM enterprise-java-runtime:1.0.0-rc1

COPY billing-api.jar /opt/app/

USER appuser

CMD ["java","-jar","billing-api.jar"]
```

### Step 6: Build & Validate the Image
Build
```bash
# cd ~/base-image-factory/billing-api
# docker build -t billing-api:1.0.0 .
```
<img width="1000" height="350" alt="image" src="https://github.com/user-attachments/assets/e8143423-0f2c-4ca4-aaa9-41429386b1d6" />

Verify / Validate 
```bash

Verify Image Creation: 
# docker images | grep billing-api
```
<img width="850" height="80" alt="image" src="https://github.com/user-attachments/assets/b7639a77-e1f8-4c66-a5c0-e24a88ece38e" />


<img width="850" height="181" alt="image" src="https://github.com/user-attachments/assets/0fef1e2e-1b62-4540-b801-c56752776284" />


