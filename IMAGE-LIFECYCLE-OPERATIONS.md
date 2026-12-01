<div align="center">
<h1>Enterprise Image Lifecycle Operations</h1>
This document demonstrates common Platform Engineering operations after images have been built.
</div>

## Objective
- Promotion without rebuilding
- Monthly patching 
- Inventory management
- Image cleanup
- Governance controls

## 1. Promotion by Re-Tagging (Never Rebuild)
After testing an image in `Dev/Test`, we should not rebuild it. The exact same artifact must be promoted through environments.
✅ Good Practice : `Build Once` then `Promote Many`

#### Login to Docker Hub
```bash
	# export DH_USER=<your-dockerhub-user>
	# docker login
```
#### Tag Release Candidate
```bash
Tag to Current image:
	# docker tag enterprise-base:1.0.0-rc1 $DH_USER/enterprise-base:1.0.0-rc1
Push:
	# docker push $DH_USER/enterprise-base:1.0.0-rc1
```
### 1.1. Promote to Dev
```bash
	# docker tag $DH_USER/enterprise-base:1.0.0-rc1 $DH_USER/enterprise-base:dev
	# docker push $DH_USER/enterprise-base:dev
```
### 1.2. Promote to Stage
```bash
	# docker tag $DH_USER/enterprise-base:1.0.0-rc1 $DH_USER/enterprise-base:stage
	# docker push $DH_USER/enterprise-base:stage
```

### 1.3. Promote to Prod
```bash
	# docker tag $DH_USER/enterprise-base:1.0.0-rc1 $DH_USER/enterprise-base:1.0.0
	# docker tag $DH_USER/enterprise-base:1.0.0-rc1 $DH_USER/enterprise-base:prod

	# docker push $DH_USER/enterprise-base:1.0.0
	# docker push $DH_USER/enterprise-base:prod

```

### 1.4. Verify Artifact Integrity
```bash
for t in 1.0.0-rc1 dev stage 1.0.0 prod; do
  echo -n "$t -> "
  docker inspect \
    --format '{{.Id}}' \
    $DH_USER/enterprise-base:$t
done
```
## 2. Monthly patching
Security patches are released monthly, without changing application logic. (e.g. 1.0.0 -> 1.0.1 -> 1.0.2 ...)
```bash
Navigate to Base Image -
# cd ~/base-image-factory/base

Rebuild -
# docker build --no-cache --build-arg BUILD_DATE="$(date -u +%Y-%m-%dT%H:%M:%SZ)" --build-arg BASE_VERSION="1.0.1" -t enterprise-base:1.0.1 .

Verify -
# docker images | grep enterprise-base

Consumer Rebuild -
Python Runtime:
	# cd ~/base-image-factory/python-runtime
	# docker build --build-arg RUNTIME_VERSION=1.0.1 -t enterprise-python-runtime:1.0.1 .
Orders API:
	# cd ~/base-image-factory/orders-api
	# docker build -t orders-api:1.0.1 .
```
### 2.1. Verify New Version
```bash
# docker history orders-api:1.0.1
```

## 3. Inventory Manamgent
Which Images Use Our Base. One of the most useful Platform Engineering task.
```bash
Verify OCI Base Labels -
# docker inspect enterprise-base:1.0.0-rc1 | jq '.[0].Config.Labels'
# docker inspect enterprise-python-runtime:1.0.0-rc1 | jq '.[0].Config.Labels'
```
```bash
Inventory Script -
---------------------------------------------------------------------------------------------------------------------------
	docker images --format '{{.Repository}}:{{.Tag}}' | while read -r img; do
	    base=$(docker inspect --format '{{index .Config.Labels "org.opencontainers.image.base.name"}}' "$img" 2>/dev/null)
    	[ -n "$base" ] && [ "$base" != "<no value>" ] && \
    	echo "$img  <--  $base"
	done
---------------------------------------------------------------------------------------------------------------------------
```
```bash
Layer Analysis - 
# docker history enterprise-python-runtime:1.0.0

Disk Usage Report -
# docker system df -v
```

## 4. Cleanup Operations
Remove Stopped Containers and clean up the space 

```bash
Remove Stopped Containers -
# docker container prune -f

Remove Dangling Images -
# docker image prune -f

Remove Unused Volumes -
# docker volume prune -f

Remove Unused Networks -
# docker network prune -f

Full Cleanup - Removes everything unused. -
# docker system prune -a -f

Check Space Recovery -
# docker system df
```

## 5. Governance controls ( Acceptance Criteria )

- [ ] Base Image runs as non-root user (appuser)
- [ ] OCI Labels present on all images
- [ ] Python Runtime inherits from Base Image
- [ ] Java Runtime inherits from Base Image
- [ ] Promotion does not rebuild artifacts
- [ ] All promotion tags reference the same image
- [ ] Monthly patch process documented
- [ ] Inventory identifies image lineage
- [ ] Cleanup procedures documented
- [ ] Docker Hub promotion validated
