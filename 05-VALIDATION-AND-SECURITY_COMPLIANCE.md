<div align="center">
<h1>Runtime Validation & Security Compliance</h1>
</div>

### Start Orders API
```bash
# docker run -d --name orders-api -p 8080:8080 orders-api:1.0.0
```

### Verify Container
```bash
# docker ps
```
<img width="1500" height="100" alt="image" src="https://github.com/user-attachments/assets/0442916f-9f45-4ee3-bc06-c842c9487d97" />

### Application Validation
1. Health Endpoint
```bash
# curl http://localhost:8080/health
```
2. Root Endpoint
```bash
# curl http://localhost:8080/
```
<img width="925" height="85" alt="image" src="https://github.com/user-attachments/assets/e012b73f-a937-49eb-9966-f384c144250b" />

### Security Validation
1. User Detail Validation
```bash
# docker exec orders-api whoami
# docker exec orders-api id
# docker exec orders-api pwd
```
2. Verify /etc Protection
```bash
# docker exec orders-api sh -c 'touch /etc/test'
```
4. Verify Application Directory Access
```bash
# docker exec orders-api sh -c 'touch /opt/app/testfile'
```
Browser base validation

<img width="550" height="175" alt="image" src="https://github.com/user-attachments/assets/2bb99303-db85-467e-abac-cdb9bdb24749" />

<img width="550" height="175" alt="image" src="https://github.com/user-attachments/assets/f3a44b26-2977-47c3-b3d6-9585c342c5a7" />


### OCI Metadata Validation
```bash
# docker history enterprise-base:1.0.0-rc1
# docker inspect enterprise-base:1.0.0-rc1 | jq '.[0].Config | {User, WorkingDir, Env, Labels}'
# docker inspect enterprise-java-runtime:1.0.0-rc1 | jq '.[0].Config | {User, WorkingDir, Env, Labels}'
# docker history enterprise-python-runtime:1.0.0-rc1
# docker history enterprise-java-runtime:1.0.0-rc1
```

### Docker Hub Promotion
```bash
Login to Docker Hub
# docker login -u <dockerhub-username>

Tag Images

# docker tag enterprise-base:1.0.0-rc1 <dockerhub-id>/enterprise-base:1.0.0-rc1
# docker tag enterprise-python-runtime:1.0.0-rc1 <dockerhub-id>/enterprise-python-runtime:1.0.0-rc1
# docker tag enterprise-java-runtime:1.0.0-rc1 <dockerhub-id>/enterprise-java-runtime:1.0.0-rc1
# docker tag orders-api:1.0.0 <dockerhub-id>/orders-api:1.0.0
```

### Push Images
```bash
# docker push <dockerhub-id>/enterprise-base:1.0.0-rc1
# docker push <dockerhub-id>/enterprise-python-runtime:1.0.0-rc1
# docker push <dockerhub-id>/enterprise-java-runtime:1.0.0-rc1
# docker push <dockerhub-id>/orders-api:1.0.0
```
