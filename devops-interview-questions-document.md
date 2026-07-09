# 100 Real-World DevOps Interview Questions
## Docker | Kubernetes | Linux | Azure | Git & GitHub
### For Beginners | Industry Expert Level

---

## 📋 Table of Contents

1. [Docker](#docker-questions) (Questions 1-20)
2. [Kubernetes](#kubernetes-questions) (Questions 21-45)
3. [Linux](#linux-questions) (Questions 46-65)
4. [Azure](#azure-questions) (Questions 66-85)
5. [Git & GitHub](#git--github-questions) (Questions 86-100)

---

# 🐳 DOCKER QUESTIONS (1-20)

## Question 1: Container Exit Code 137
**Scenario:** Your production container keeps exiting with code 137. You restart it and it works fine, but after a few hours, it crashes again with the same exit code. What do you do?

**Explanation:**
Exit code 137 = 128 + 9 = SIGKILL (signal 9). This means the container was forcefully killed, typically by the OOM Killer (Out of Memory Killer).

**Troubleshooting Steps:**
- Check container logs: `docker logs <container-id>`
- Check memory usage: `docker stats <container-id>`
- Inspect container: `docker inspect <container-id>`
- Look at docker daemon logs: `sudo journalctl -u docker`
- Set memory limits in docker-compose or docker run command:
  ```yaml
  # docker-compose.yml
  services:
    app:
      mem_limit: 512m
      mem_reservation: 256m
  ```

**Prevention:** Always set appropriate memory limits and implement health checks.

---

## Question 2: Docker Image Layer Caching Issues
**Scenario:** You modified just one file in your Dockerfile, but the entire image rebuild takes 15 minutes instead of 2 minutes. Why is this happening and how do you fix it?

**Explanation:**
Docker builds layers sequentially. If you modify a layer that comes BEFORE other layers, Docker must rebuild all subsequent layers because they depend on the previous state.

**Bad Example:**
```dockerfile
FROM node:18
COPY . /app          # ← This changes often (BAD placement)
RUN npm install      # ← This is expensive and runs every time
WORKDIR /app
```

**Good Example:**
```dockerfile
FROM node:18
WORKDIR /app
COPY package*.json ./  # ← Copy only dependency files first
RUN npm install        # ← Run once, cacheable
COPY . .               # ← Copy source code last
```

**Key Principle:** Order matters! Put things that change less frequently BEFORE things that change more often.

---

## Question 3: Cannot Connect to Docker Daemon
**Scenario:** You run `docker ps` and get: "Cannot connect to the Docker daemon. Is the docker daemon running?"

**Explanation:**
This error occurs when the Docker socket is unavailable or the user lacks permissions.

**Solutions:**
```bash
# 1. Check if Docker is running
sudo systemctl status docker
sudo systemctl start docker

# 2. Check socket permissions
ls -la /var/run/docker.sock

# 3. Add user to docker group (if permission issue)
sudo usermod -aG docker $USER
# Then logout and login again

# 4. Verify Docker socket exists
sudo ls -la /var/run/docker.sock
```

**Security Note:** Adding users to the docker group gives root equivalent access. Use carefully.

---

## Question 4: Port Already Allocated
**Scenario:** You try to start a container on port 8080 but get "port is already allocated." Another container is using it.

**Troubleshooting:**
```bash
# Find what's using port 8080
sudo netstat -tlnp | grep 8080
# or
sudo lsof -i :8080

# List all container port mappings
docker ps --format "table {{.Names}}\t{{.Ports}}"

# Check docker-compose services
docker-compose ps
```

**Solutions:**
1. Stop the other container: `docker stop <container-name>`
2. Map to different host port:
   ```yaml
   ports:
     - "8081:80"  # Host port 8081 → Container port 80
   ```
3. Use port 0 for random port assignment: `"0:80"`

---

## Question 5: Docker Compose Service Not Starting
**Scenario:** `docker-compose up` fails with "network not found" error. Services were working yesterday.

**Explanation:**
This happens when the default network gets deleted (e.g., after `docker-compose down` with `--remove-orphans` or system cleanup).

**Solutions:**
```bash
# Recreate networks
docker-compose down
docker-compose up -d

# Or explicitly recreate networks
docker network ls
docker network prune  # Careful! Removes unused networks

# Check network in compose file
networks:
  default:
    driver: bridge
    name: my_custom_network
```

---

## Question 6: Container Using 100% CPU
**Scenario:** Production server CPU spikes to 100%. You suspect a container. How do you identify the culprit and fix it?

**Diagnosis:**
```bash
# See CPU usage per container (live)
docker stats

# Top CPU-consuming processes inside container
docker exec -it <container> top

# Detailed container info
docker inspect <container> | grep -i cpu

# Resource constraints in docker-compose
docker-compose top

# Check which container is causing load
docker ps --format "table {{.Names}}\t{{.CPUPerc}}\t{{.MemUsage}}"
```

**Solution:**
```yaml
services:
  app:
    cpus: 0.5        # Limit to 50% of one CPU
    cpuset: "0,1"    # Use only CPU cores 0 and 1
    cpu_shares: 512  # Relative weight
```

---

## Question 7: Docker Build Failing with No Space Left
**Scenario:** `docker build` fails with "no space left on device" error.

**Solutions:**
```bash
# Check disk usage
docker system df
docker system df -v  # Verbose

# Clean up
docker system prune -a        # Remove all unused images, containers, networks
docker system prune --volumes # Include volumes (CAREFUL!)

# Remove specific resources
docker image prune -a
docker container prune
docker volume prune

# Remove all containers/images
docker stop $(docker ps -aq)
docker rm $(docker ps -aq)
docker rmi $(docker images -q)

# Remove dangling images
docker image prune
```

**Prevention:** Set storage limits in daemon.json:
```json
{
  "storage-driver": "overlay2",
  "data-root": "/mnt/docker",
  "log-driver": "json-file",
  "log-opts": {"max-size": "10m", "max-file": "3"}
}
```

---

## Question 8: Application Not Receiving Traffic Inside Container
**Scenario:** Your app works locally but inside Docker it doesn't respond. Container is running but unreachable.

**Common Causes & Solutions:**

1. **App binding to localhost instead of 0.0.0.0:**
   ```python
   # Wrong - only accessible inside container
   app.run(host='127.0.0.1', port=5000)
   
   # Correct - accessible externally
   app.run(host='0.0.0.0', port=5000)
   ```

2. **Port not exposed:**
   ```yaml
   ports:
     - "5000:5000"
   ```

3. **App listening on different port than exposed:**
   ```yaml
   # Container internal port is 3000, not 5000
   ports:
     - "8080:3000"
   ```

4. **Health check issue:**
   ```yaml
   healthcheck:
     test: ["CMD", "curl", "-f", "http://localhost:5000/health"]
     interval: 30s
     timeout: 10s
     retries: 3
   ```

---

## Question 9: Data Persists in Container After Restart
**Scenario:** You updated your app but container still has old data. You want fresh data but keep the container.

**Explanation:**
By default, container filesystem is persistent across restarts. Data is only lost when container is deleted.

**Solutions:**
```bash
# Recreate container with fresh data
docker-compose down -v  # -v removes volumes (DATA LOSS!)
docker-compose up -d

# Or delete specific volumes
docker volume rm <volume-name>

# Execute fresh data script
docker exec -it <container> ./init-script.sh

# Use named volumes for persistent data
# docker-compose.yml
volumes:
  db-data:
    driver: local
```

**For Development:**
```yaml
# Mount source code as volume (live reload)
volumes:
  - ./app:/app
  - /app/node_modules  # Anonymous volume to protect node_modules
```

---

## Question 10: Multi-Stage Docker Build
**Scenario:** Your production Docker image is 2GB but should be only 100MB. How do you reduce it?

**Solution - Multi-Stage Build:**
```dockerfile
# Stage 1: Build
FROM node:18 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build

# Stage 2: Production (Small image)
FROM node:18-alpine AS production
WORKDIR /app
# Copy only built artifacts and dependencies
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package*.json ./

# Run as non-root user
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

CMD ["node", "dist/index.js"]
```

**Benefits:**
- Alpine base: ~5MB vs ~900MB for full Node
- No build tools in final image
- Smaller attack surface

---

## Question 11: Debugging a Crashed Container
**Scenario:** A container crashes immediately after starting. You need to debug but can't see logs.

**Techniques:**
```bash
# Override entrypoint to stay alive
docker run -it --entrypoint /bin/sh <image-name>

# Check exit code
docker ps -a | grep <container>
echo $?

# Inspect in detail
docker inspect <container>

# Check overlay filesystem
docker diff <container>

# Run in foreground mode
docker run -it <image-name> /bin/sh

# Use docker events for real-time debug
docker events --since '10m' | grep <container-name>
```

**Common Causes:**
- Wrong entrypoint/cmd
- Missing environment variables
- Application error on startup
- Permission denied on mounted files

---

## Question 12: Docker HEALTHCHECK Not Working
**Scenario:** You defined HEALTHCHECK but container never becomes healthy. It's running but marked unhealthy.

**Debug Steps:**
```bash
# Check health status
docker inspect --format='{{.State.Health}}' <container>

# Manually run health check command
docker exec <container> curl -f http://localhost:5000/health

# Check health check logs
docker inspect <container> | jq '.[0].State.Health.Log'

# Common mistakes in Dockerfile
HEALTHCHECK --interval=30s --timeout=3s --retries=3 CMD curl -f http://localhost:5000/ || exit 1

# If using Alpine, curl might not be installed
HEALTHCHECK --interval=30s CMD wget --spider http://localhost:5000/ || exit 1
```

**Important:** Health check command must be INSIDE container, not on host.

---

## Question 13: .dockerignore Not Working
**Scenario:** Despite .dockerignore, node_modules still appear in your image.

**Explanation:**
`.dockerignore` only excludes files from the `COPY . .` command. If you explicitly `COPY node_modules ./`, it will still be copied.

**Check your Dockerfile:**
```dockerfile
# This respects .dockerignore (good)
COPY . .

# This ignores .dockerignore (bad)
COPY node_modules ./node_modules
```

**Proper .dockerignore:**
```
# Git
.git
.gitignore

# Dependencies
node_modules
npm-debug.log

# IDE
.vscode
.idea

# Build outputs
dist
build

# Logs
*.log
npm-debug.log*

# OS
.DS_Store
Thumbs.db

# Secrets
*.env
.env.local
```

---

## Question 14: Container Security - Running as Root
**Scenario:** Security audit shows containers running as root. How do you fix this?

**Solution:**
```dockerfile
# Create non-root user
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

# Switch to non-root user
USER appuser

# Your application code
```

**Or in docker-compose:**
```yaml
services:
  app:
    user: "1000:1000"  # UID:GID
    security_opt:
      - no-new-privileges:true
    read_only: true    # Filesystem read-only
    tmpfs:
      - /tmp           # In-memory temp files
```

**Docker Scan:**
```bash
docker scan <image-name>
trivy image <image-name>
docker scout cves <image>
```

---

## Question 15: Docker Networking - Container-to-Container Communication
**Scenario:** You have two containers: `web` and `api`. Web needs to call API but connection fails.

**Solution (docker-compose):**
```yaml
version: '3.8'
services:
  web:
    image: nginx
    ports:
      - "80:80"
    depends_on:
      - api

  api:
    image: my-api
    environment:
      - DATABASE_URL=postgres://db:5432/mydb
      # Use service name as hostname!

  db:
    image: postgres:15
```

**Key Point:** Use service name (`api`) as hostname. Docker's DNS resolves it to container's IP.

**Verify connectivity:**
```bash
docker exec -it web ping api
docker exec -it web curl http://api:3000/health
```

---

## Question 16: Environment Variables Not Being Read
**Scenario:** Your app expects `DATABASE_URL` env var but it's not being read inside container.

**Debug & Solutions:**
```bash
# Check if env var is set
docker exec <container> env | grep DATABASE

# Check in docker-compose
docker-compose config  # Shows merged configuration

# Inspect container
docker inspect <container> | grep -A 10 Env

# Set in command line
docker run -e DATABASE_URL="postgres://..." my-image

# Set in docker-compose
environment:
  - DATABASE_URL=postgres://user:pass@host:5432/db

# From .env file
env_file:
  - ./database.env

# Secrets (more secure)
environment:
  - DATABASE_URL=file:///run/secrets/db_url
```

---

## Question 17: Container Logs Filling Up Disk
**Scenario:** Docker logs are consuming 50GB and filling up disk. How do you manage this?

**Configuration:**
```json
// /etc/docker/daemon.json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

**Or in docker-compose:**
```yaml
logging:
  driver: json-file
  options:
    max-size: "10m"
    max-file: "3"
```

**For running containers:**
```bash
# Truncate logs (careful!)
truncate -s 0 /var/lib/docker/containers/*/*-json.log

# Or use log rotation
docker logs --tail 100 <container>
docker logs --since 1h <container>
```

---

## Question 18: Image Build Fails on CI but Works Locally
**Scenario:** Docker build succeeds on your machine but fails on GitHub Actions.

**Common Causes:**
1. **Different architecture:** CI might use different base images
2. **Build cache:** CI has no cache
3. **Resource limits:** CI has less CPU/memory
4. **Secrets:** Missing environment variables

**Solutions:**
```yaml
# GitHub Actions
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Build with no cache
        run: docker build --no-cache -t myapp:${{ github.sha }} .
      
      - name: Multi-platform build
        uses: docker/setup-buildx-action@v3
        
      - name: Build for multiple platforms
        run: |
          docker buildx build --platform linux/amd64,linux/arm64 \
            -t myapp:latest --push .
```

**Always test with:** `docker build --no-cache -t test .`

---

## Question 19: Docker Volume Backup/Restore
**Scenario:** You need to migrate a database volume from one server to another without downtime.

**Backup Process:**
```bash
# Create backup container
docker run --rm \
  -v myvolume:/source \
  -v $(pwd):/backup \
  alpine tar czf /backup/volume-backup.tar.gz -C /source .
```

**Restore Process:**
```bash
# On new server
docker volume create newvolume

docker run --rm \
  -v newvolume:/target \
  -v $(pwd):/backup \
  alpine tar xzf /backup/volume-backup.tar.gz -C /target
```

**Live Migration (minimal downtime):**
```bash
# 1. Start replication
# 2. Keep old container running
# 3. Do final sync
# 4. Switch connections
# 5. Stop old container
```

---

## Question 20: Docker-in-Docker (DinD)
**Scenario:** Your CI pipeline needs to build Docker images inside a container. How do you enable DinD?

**Option 1: Docker socket mounting (Simple but less secure)**
```yaml
# docker-compose.yml for CI
services:
  builder:
    image: docker:24-dind
    privileged: true
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
```

**Option 2: DinD service in GitHub Actions**
```yaml
services:
  docker:
    image: docker:24-dind
    ports:
      - 2375:2375
    options: --privileged
```

**Option 3: Kaniko (More secure, no daemon needed)**
```yaml
- name: Build image with Kaniko
  uses: azure/kaniko@v1
  args:
    - --context .
    - --destination myregistry.azurecr.io/myapp:latest
```

---

# ☸️ KUBERNETES QUESTIONS (21-45)

## Question 21: Pod Stuck in Pending State
**Scenario:** A pod is stuck in `Pending` status. It was working yesterday.

**Diagnosis:**
```bash
# Get detailed pod status
kubectl describe pod <pod-name> -n <namespace>

# Check events at namespace level
kubectl get events -n <namespace> --sort-by='.lastTimestamp'

# Common causes:
# 1. Insufficient resources
kubectl describe node <node-name>
kubectl top node

# 2. Pending PVC
kubectl get pvc
kubectl describe pvc <pvc-name>

# 3. Node selectors/tolerations not matching
kubectl get pod -o wide
```

**Solutions:**
```bash
# Delete pending pod to retry
kubectl delete pod <pod-name>

# Scale down/up to reschedule
kubectl scale deployment <deployment> --replicas=0
kubectl scale deployment <deployment> --replicas=3

# Add node affinity if needed
kubectl label node <node-name> disk=ssd
```

---

## Question 22: CrashLoopBackOff Loop
**Scenario:** Pod keeps crashing and restarting. Logs show "Killed" or exit code 137.

**Diagnosis:**
```bash
# Check recent logs
kubectl logs <pod-name> --previous

# Check resource limits
kubectl describe pod <pod-name> | grep -A 5 "Limits"

# Check OOMKilled status
kubectl get pod <pod-name> -o jsonpath='{.status.containerStatuses[*].state.terminated.reason}'

# Check node resources
kubectl describe node <node-name> | grep -A 5 "Allocated resources"
```

**Common Causes:**
1. **OOMKilled** - Memory limit too low
2. **OOMKilled** - Memory leak in application
3. **Exit 1** - Application error
4. **Exit 0 but restart** - Health check misconfigured

**Fix:**
```yaml
resources:
  requests:
    memory: "128Mi"
    cpu: "100m"
  limits:
    memory: "512Mi"
    cpu: "500m"
```

---

## Question 23: Service Not Routing Traffic to Pods
**Scenario:** Service exists but `curl` inside cluster returns nothing.

**Diagnosis:**
```bash
# List all endpoints
kubectl get endpoints <service-name>

# Check if pods match service selector
kubectl get svc <service-name> -o jsonpath='{.spec.selector}'
kubectl get pods -l "app=myapp" --show-labels

# Test from different pod
kubectl run test --rm -it --image=busybox -- sh
# Then: wget -qO- http://service-name:port

# Check service type
kubectl get svc <service-name>
```

**Common Issues:**
1. **Selector mismatch:** Pod labels don't match service selector
2. **Pod not ready:** Service only routes to ready pods
3. **Wrong port:** Service port != container port
4. **Headless service:** DNS returns pod IPs, not single IP

**Fix Example:**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app: myapp  # Must match pod labels!
  ports:
    - protocol: TCP
      port: 80        # Service port
      targetPort: 8080 # Container port
```

---

## Question 24: Rolling Update Stuck
**Scenario:** Deployment rolling update is stuck. New pods are not becoming ready.

**Diagnosis:**
```bash
# Check rollout status
kubectl rollout status deployment/<name>

# Check deployment conditions
kubectl describe deployment <name> | grep -A 10 Conditions

# Check pod status
kubectl get pods -l app=myapp

# Check why pods aren't ready
kubectl describe pod <new-pod>
kubectl logs <new-pod> --previous
```

**Solutions:**
```bash
# Check if there's a policy set
kubectl get deployment <name> -o jsonpath='{.spec.strategy}' 

# Pause and resume rollout
kubectl rollout pause deployment/<name>
kubectl rollout resume deployment/<name>

# Rollback to previous
kubectl rollout undo deployment/<name>

# Or rollback to specific revision
kubectl rollout undo deployment/<name> --to-revision=2

# Force replace deployment
kubectl replace --force -f deployment.yaml
```

---

## Question 25: Ingress Not Working
**Scenario:** Ingress controller is installed but domain returns 404.

**Diagnosis:**
```bash
# Check ingress controller pods
kubectl get pods -n ingress-nginx

# Check ingress resource
kubectl describe ingress <ingress-name>

# Check ingress class
kubectl get ingressclass

# Test with curl
curl -v http://<ingress-ip>/ -H "Host: mydomain.com"

# Check CoreDNS
kubectl run dnsutils --rm -it --image=busybox -- nslookup kubernetes.default
```

**Common Issues:**
1. **Wrong ingress class:** Not annotated correctly
2. **No backend service:** Service name doesn't match
3. **Pod not ready:** Ingress still shows old backends
4. **TLS cert issue:** Certificate not provisioned

**Fix:**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  ingressClassName: nginx
  rules:
    - host: mydomain.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: my-service
                port:
                  number: 80
```

---

## Question 26: PV Stuck in Pending/Released
**Scenario:** PersistentVolume is stuck in "Pending" or "Released" state after PVC deletion.

**Diagnosis:**
```bash
kubectl get pv
kubectl describe pv <pv-name>

# Check if PVC still exists
kubectl get pvc --all-namespaces
```

**Solutions:**
```bash
# For Retain policy volumes stuck in Released
# 1. Delete the PV
kubectl delete pv <pv-name>

# 2. Or manually fix the status
kubectl patch pv <pv-name> -p '{"status":{"phase":"Available"}}'

# For Released volumes needing cleanup on cloud
# Delete the PV to trigger cloud storage cleanup
kubectl delete pv <pv-name>
```

**Prevention - Use StorageClass with reclaimPolicy:**
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: managed-premium
provisioner: kubernetes.io/azure-disk
reclaimPolicy: Delete  # or Retain
volumeBindingMode: WaitForFirstConsumer
```

---

## Question 27: DNS Resolution Not Working
**Scenario:** Pods can't resolve service names. Application throws "name or service not known" errors.

**Diagnosis:**
```bash
# Test DNS from pod
kubectl exec -it <pod> -- nslookup kubernetes.default
kubectl exec -it <pod> -- nslookup my-service

# Check CoreDNS pods
kubectl get pods -n kube-system -l k8s-app=kube-dns

# Check resolv.conf
kubectl exec -it <pod> -- cat /etc/resolv.conf

# Check CoreDNS logs
kubectl logs -n kube-system -l k8s-app=kube-dns --tail=100
```

**Common Causes & Fixes:**

1. **Incorrect search domain:**
```yaml
# Add to pod spec
dnsConfig:
  nameservers:
    - 8.8.8.8
  searches:
    - default.svc.cluster.local
    - svc.cluster.local
    - cluster.local
```

2. **CoreDNS issues:**
```bash
# Restart CoreDNS
kubectl rollout restart deployment/coredns -n kube-system

# Check ConfigMap
kubectl get configmap coredns -n kube-system -o yaml
```

3. **Network policy blocking:**
```yaml
# Allow DNS traffic
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
spec:
  podSelector:
    matchLabels:
      k8s-app: kube-dns
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector: {}
```

---

## Question 28: Resource Quota Exceeded
**Scenario:** "Forbidden: exceeded quota" error when creating resources.

**Diagnosis:**
```bash
# Check namespace quotas
kubectl describe resourcequota -n <namespace>

# See what's using resources
kubectl describe limitrange -n <namespace>

# Check namespace resource usage
kubectl top namespace <namespace>
```

**Solution:**
```yaml
# Option 1: Request less
resources:
  requests:
    memory: "256Mi"  # Reduce
  limits:
    memory: "512Mi"

# Option 2: Update quota
apiVersion: v1
kind: ResourceQuota
metadata:
  name: my-quota
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
```

---

## Question 29: HorizontalPodAutoscaler Not Scaling
**Scenario:** HPA is defined but pods aren't scaling up when load increases.

**Diagnosis:**
```bash
# Check HPA status
kubectl get hpa -n <namespace>
kubectl describe hpa <hpa-name> -n <namespace>

# Check metrics server
kubectl get apiservices | grep metrics
kubectl top pods -n <namespace>

# Check HPA conditions
kubectl get hpa <hpa-name> -o jsonpath='{.status.conditions}'
```

**Common Issues:**

1. **Metrics server not running:**
```bash
# Install metrics-server if missing
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

2. **Pod doesn't have resource requests:**
```yaml
# HPA scales based on utilization % of requests
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
```

3. **Scale-down delay:**
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 1
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300
```

---

## Question 30: Taint/Toleration Issue
**Scenario:** Pods aren't scheduling to a specific node despite having resources available.

**Diagnosis:**
```bash
# Check node taints
kubectl describe node <node-name> | grep Taint

# Check pod tolerations
kubectl describe pod <pod-name> | grep Toleration

# Check pod affinity
kubectl describe pod <pod-name> | grep -A 20 "Affinity"
```

**Understanding Taints:**
```bash
# Common taints
node.kubernetes.io/not-ready:NoSchedule
node.cloudprovider.kubernetes.io/uninitialized:NoSchedule
dedicated=production:NoSchedule

# Nodes with GPU
nvidia.com/gpu:Present
```

**Solutions:**

1. **Add toleration to pod:**
```yaml
tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "production"
    effect: "NoSchedule"
```

2. **Or use node affinity instead:**
```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
        - matchExpressions:
            - key: "dedicated"
              operator: In
              values: ["production", "staging"]
```

---

## Question 31: Secret Not Visible as Environment Variable
**Scenario:** You created a Secret but pod can't read it as environment variable.

**Diagnosis:**
```bash
# Check if secret exists
kubectl get secret <secret-name> -n <namespace>

# Check if it's being referenced correctly
kubectl get pod <pod-name> -o jsonpath='{.spec.containers[*].env}'
```

**Common Mistakes:**
```yaml
# Wrong: using value (static)
env:
  - name: DB_PASSWORD
    value: "secretvalue"  # Don't do this!

# Correct: using valueFrom
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: my-secret
        key: db-password
```

**Ensure secret exists in same namespace:**
```bash
kubectl get secret <secret-name> -n <namespace>
# If not, create it:
kubectl create secret generic my-secret \
  --from-literal=db-password=mysecretpassword \
  -n <namespace>
```

---

## Question 32: Job Not Completing
**Scenario:** Kubernetes Job runs but never completes. It's in "Running" state forever.

**Diagnosis:**
```bash
# Check job status
kubectl get job <job-name>
kubectl describe job <job-name>

# Check pods
kubectl get pods -l job-name=<job-name>

# Check pod logs
kubectl logs <pod-name>

# Check backoff limit
kubectl get job <job-name> -o jsonpath='{.spec.backoffLimit}'
```

**Common Issues & Solutions:**

1. **Missing command or wrong image:**
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: my-job
spec:
  template:
    spec:
      containers:
        - name: worker
          image: my-image:latest
          command: ["python", "process.py"]  # Don't forget!
      restartPolicy: OnFailure  # Default is Never!
```

2. **Infinite loop in script:**
```yaml
spec:
  activeDeadlineSeconds: 600  # Job fails after 10 minutes
  backoffLimit: 3             # Retry up to 3 times
```

3. **TTL controller not cleaning:**
```yaml
spec:
  ttlSecondsAfterFinished: 100  # Cleanup after 100 seconds
```

---

## Question 33: ConfigMap Update Not Reflecting
**Scenario:** You updated ConfigMap but application still uses old values.

**Understanding:**
- ConfigMap is NOT automatically updated in pods
- Pods need to be restarted to pick up changes
- Or use volume mount with subPath (then restart still needed)

**Solutions:**

1. **Volume mount (not subPath) - Still needs restart:**
```yaml
volumes:
  - name: config
    configMap:
      name: my-config
      items:
        - key: config.json
          path: config.json
```

2. **Automatic reload with config watcher (application feature):**
   - Use tools like: https://github.com/krallin/tini
   - Application watches file changes

3. **Use external config management:**
   - Consul
   - Spring Cloud Config
   - etcd

4. **Quick restart:**
```bash
# Rolling restart all pods in deployment
kubectl rollout restart deployment/<name> -n <namespace>

# Or just update annotation to trigger restart
kubectl patch deployment/<name> -n <namespace> \
  -p '{"spec":{"template":{"metadata":{"annotations":{"restart-date":"'$(date +%s)'"}}}}}'
```

---

## Question 34: Pod Disruption Budget Not Working
**Scenario:** PDB is set but pods are still being evicted during drain.

**Diagnosis:**
```bash
# Check PDB status
kubectl get pdb <pdb-name>
kubectl describe pdb <pdb-name>

# Check if it's applied to correct pods
kubectl get pods -l app=myapp
```

**Common Issue - Selector doesn't match:**
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: my-pdb
spec:
  selector:
    matchLabels:
      app: myapp  # Must match deployment labels!
  maxUnavailable: 1
```

**Verification:**
```bash
# Ensure PDB is satisfied before drain
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data

# Check number of available pods vs minAvailable
kubectl get pods -l app=myapp | grep -c "Running"
```

---

## Question 35: Custom Resource Definition (CRD) Error
**Scenario:** When applying a YAML, you get "no matches for kind X in version Y"

**Explanation:**
CRD isn't installed yet, or you're using wrong apiVersion.

**Solutions:**
```bash
# Check if CRD exists
kubectl get crd | grep <resource-name>

# Install CRD first
kubectl apply -f https://operatorframework.github.io/operator-lifecycle-manager/

# Check correct API version
# V1 for stable APIs
apiVersion: apps/v1  # Deployment, DaemonSet, StatefulSet

# Batch APIs
apiVersion: batch/v1  # Job
apiVersion: batch/v1beta1  # CronJob

# Custom resources - check documentation
apiVersion: operators.coreos.com/v1alpha1  # Operator Lifecycle Manager
```

---

## Question 36: kubectl Memory Issue
**Scenario:** kubectl commands are slow or failing due to memory issues.

**Diagnosis & Solutions:**
```bash
# Check kubectl version
kubectl version --client

# Use compact output
kubectl get pods -o compact

# Use specific namespace
kubectl config set-context --current --namespace=<namespace>

# Use label selectors to reduce output
kubectl get pods -l app=myapp,env=production

# Watch specific resources
kubectl get pods --watch &

# Use JSON path for specific fields
kubectl get pod my-pod -o jsonpath='{.status.podIP}'

# Increase kubectl QPS (in kubeconfig)
apiVersion: v1
kind: Config
clusters:
  - name: my-cluster
    cluster:
      server: https://kubernetes.default.svc
      certificate-authority-data: ...
preferences: {}
contexts:
  - name: my-context
    context:
      cluster: my-cluster
      namespace: default
      user: my-user
current-context: my-context
users:
  - name: my-user
    user:
      token: ...
```

---

## Question 37: NetworkPolicy Not Blocking Traffic
**Scenario:** You added NetworkPolicy but pods can still access each other.

**Understanding:**
- NetworkPolicy defaults to ALLOW ALL if no policy exists
- Once a NetworkPolicy is applied, only allowed traffic is permitted
- NetworkPolicy requires CNI plugin supporting it (Calico, Cilium, etc.)

**Diagnosis:**
```bash
# Check if CNI supports NetworkPolicy
kubectl get pods -n kube-system
# Look for: calico-node, kube-calico, cilium, canal

# Check applied policies
kubectl get networkpolicy -n <namespace>

# Describe policy
kubectl describe networkpolicy <policy-name>
```

**Correct NetworkPolicy:**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
spec:
  podSelector: {}  # Selects all pods in namespace
  policyTypes:
    - Ingress
    - Egress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-app-to-db
spec:
  podSelector:
    matchLabels:
      app: database
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: backend
      ports:
        - protocol: TCP
          port: 5432
```

---

## Question 38: DaemonSet Not Deploying to All Nodes
**Scenario:** DaemonSet should run on all nodes but some nodes don't have the pod.

**Diagnosis:**
```bash
# Check DaemonSet status
kubectl get daemonset <name> -n <namespace>
kubectl describe daemonset <name> -n <namespace>

# Check node status
kubectl get nodes
kubectl describe node <node-name> | grep -A 5 "Conditions"

# Check tolerations
kubectl get daemonset <name> -o jsonpath='{.spec.template.spec.tolerations}'
```

**Common Causes:**
1. **Node has taint but DaemonSet doesn't tolerate it:**
   ```yaml
   tolerations:
     - key: "node.kubernetes.io/not-ready"
       operator: "Exists"
       effect: "NoSchedule"
     - key: "dedicated"
       operator: "Equal"
       value: "gpu"
       effect: "NoSchedule"
   ```

2. **Node is cordoned:**
   ```bash
   kubectl uncordon <node-name>
   ```

3. **Insufficient resources on some nodes:**
   ```bash
   kubectl top node
   ```

---

## Question 39: StatefulSet Pods Stuck in Pending
**Scenario:** StatefulSet pods won't start, stuck in Pending.

**Diagnosis:**
```bash
# Check StatefulSet
kubectl get statefulset <name> -n <namespace>
kubectl describe statefulset <name> -n <namespace>

# Check PVCs
kubectl get pvc -n <namespace>
kubectl describe pvc <pvc-name>

# Check events
kubectl get events -n <namespace> --sort-by='.lastTimestamp' | tail -20
```

**Common Causes:**

1. **PVC not bound:**
   ```bash
   # PVC stuck in Pending
   kubectl describe pvc <pvc-name>
   # Check StorageClass exists
   kubectl get storageclass
   ```

2. **PVC waiting for VolumeBinding:**
   ```yaml
   # Use WaitForFirstConsumer mode
   storageClassName: standard
   volumeBindingMode: WaitForFirstConsumer
   ```

3. **Too many pods for available PVs:**
   - Storage quota reached
   - Not enough persistent volumes

---

## Question 40: Certificate Expiration Issue
**Scenario:** Kubernetes cluster certificate expires, kubectl stops working.

**Diagnosis:**
```bash
# Check certificate expiration
kubectl version  # Will show warning if expired

# Check kubelet certificate
openssl x509 -in /var/lib/kubelet/pki/certificate.crt -noout -dates

# Check all certs
ls -la /etc/kubernetes/pki/
```

**Fix:**
```bash
# Renew kubelet certificates on node
sudo kubeadm alpha certs renew all
sudo systemctl restart kubelet

# If etcd certs need renewal
sudo kubeadm alpha certs renew etcd-server
sudo kubeadm alpha certs renew etcd-peer
sudo kubeadm alpha certs renew etcd-healthcheck
```

**Prevention:**
- Use cert-manager for automatic certificate management
- Set up certificate expiration alerts
- Regular cluster upgrades

---

## Question 41: etcd Backup and Restore
**Scenario:** Cluster is broken and you need to restore from etcd backup.

**Process:**
```bash
# BACKUP
ETCD_POD=$(kubectl get pods -n kube-system -l component=etcd -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n kube-system $ETCD_POD -- sh -c \
  'etcdctl --endpoints=https://127.0.0.1:2379 \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  snapshot save /backup/etcd-snapshot.db'

# COPY BACKUP
kubectl cp kube-system/$ETCD_POD:/backup/etcd-snapshot.db ./etcd-snapshot.db

# RESTORE (On control plane node)
sudo systemctl stop kubelet
sudo etcdctl snapshot restore ./etcd-snapshot.db \
  --data-dir=/var/lib/etcd/restore \
  --initial-cluster=<original-cluster-info>
# Update etcd Pod manifest to use new data dir
sudo systemctl start kubelet
```

---

## Question 42: Upgrading Kubernetes Cluster
**Scenario:** You need to upgrade Kubernetes from 1.26 to 1.28 with minimal downtime.

**Process:**
```bash
# 1. Check current version
kubectl version --short
kubelet --version

# 2. Check available versions
kubeadm upgrade list

# 3. Upgrade control plane (on each control plane node)
sudo kubeadm upgrade apply v1.28.0

# 4. Drain control plane node
kubectl drain <control-plane-node> --ignore-daemonsets

# 5. Upgrade kubelet
sudo apt-get update
sudo apt-get install -y kubelet=1.28.0-*
sudo systemctl restart kubelet

# 6. Uncordon node
kubectl uncordon <control-plane-node>

# 7. Repeat for worker nodes (drain, upgrade, restart, uncordon)
```

**Precautions:**
- Always backup etcd before upgrading
- Check compatibility of existing workloads
- Test in staging environment first
- Keep previous version images available

---

## Question 43: Debugging Service Mesh Issues
**Scenario:** Using Istio/Linkerd and traffic isn't routing correctly.

**Diagnosis (Istio):**
```bash
# Check Envoy sidecar
kubectl get pod <pod> -o jsonpath='{.spec.containers[*].name}'

# Check proxy status
istioctl proxy-status

# Check virtual service
kubectl get virtualservice -n <namespace>
istioctl analyze -n <namespace>

# Check destination rules
istioctl destination rule get <service> -n <namespace>

# Check mTLS status
istioctl authz policy list -n <namespace>

# Check logs
kubectl logs <pod> -c istio-proxy

# Check traffic using kiali (UI)
```

**Common Issues:**
- Missing sidecar injection
- VirtualService/DestinationRule misconfiguration
- Load balancing policy not applied
- Timeout settings too short

---

## Question 44: Pod Priority and Preemption
**Scenario:** High priority pod can't be scheduled because resources are taken by lower priority pods.

**Understanding:**
```yaml
# Define PriorityClass
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000000
globalDefault: false
description: "High priority production workloads"
---
# Use it in pod
apiVersion: v1
kind: Pod
metadata:
  name: critical-app
spec:
  priorityClassName: high-priority
  containers:
    - name: app
      image: my-app
```

**Diagnosis:**
```bash
# Check if pods are being preempted
kubectl get events | grep "Preempt"

# Check pod priorities
kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.priority}{"\t"}{.spec.priorityClassName}{"\n"}{end}'
```

---

## Question 45: Kubernetes Monitoring with Prometheus
**Scenario:** You need to monitor pod resource usage and set up alerts.

**Setup:**
```bash
# Install Prometheus Operator
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install prometheus prometheus-community/kube-prometheus-stack

# Access dashboards
kubectl port-forward svc/prometheus-grafana 3000:80
# Default credentials: admin/prom-operator
```

**Key Metrics:**
```yaml
# Example PrometheusQuery
# Pod CPU usage
sum(rate(container_cpu_usage_seconds_total{namespace="production"}[5m])) by (pod)

# Pod memory usage
container_memory_working_set_bytes{pod=~"my-app-.*"}

# Alert rule
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: memory-alert
spec:
  groups:
    - name: app-alerts
      rules:
        - alert: HighMemoryUsage
          expr: container_memory_working_set_bytes{pod=~"production-.*"} > 500Mi
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "High memory usage on pod {{ $labels.pod }}"
```

---

# 🐧 LINUX QUESTIONS (46-65)

## Question 46: Server Running Out of Disk Space
**Scenario:** Server has no disk space. Services are failing. You need to quickly find and free space.

**Diagnosis:**
```bash
# Check disk usage
df -h
df -hT  # With filesystem type

# Find largest directories
du -sh /* 2>/dev/null | sort -h
du -h --max-depth=1 / 2>/dev/null | sort -h

# Find large files
find / -type f -size +100M -exec ls -lh {} \; 2>/dev/null

# Check inode usage
df -i
```

**Cleanup Commands:**
```bash
# Clean package cache
sudo apt clean && sudo apt autoremove -y  # Debian/Ubuntu
sudo yum clean all                          # RHEL/CentOS

# Clean old logs
sudo journalctl --vacuum-size=100M
sudo find /var/log -type f -name "*.gz" -mtime +30 -delete

# Find and clean large log files
find /var -type f -name "*.log" -size +100M

# Clean Docker (if installed)
docker system prune -a

# Clean temporary files
sudo rm -rf /tmp/*
sudo rm -rf /var/tmp/*
```

---

## Question 47: High CPU Usage - Finding the Culprit
**Scenario:** Server CPU is at 100%. Need to identify the process causing this.

**Diagnosis:**
```bash
# Top command (live)
top
htop  # More detailed

# Find top CPU processes
ps aux --sort=-%cpu | head -20

# Find specific process
ps -eo pid,user,%cpu,%mem,cmd --sort=-%cpu | head -20

# Check for runaway processes
top -b -n 1 | head -20

# Check which process is in D state (uninterruptible sleep)
ps aux | awk '$8 ~ /D/ {print}'

# Check CPU by core
mpstat -P ALL 1

# Trace system calls of process
strace -p <pid> 2>&1 | head -20
```

**Solutions:**
```bash
# Kill process
kill -15 <pid>  # Graceful
kill -9 <pid>   # Force kill

# Renice process
renice +10 <pid>  # Lower priority

# Limit CPU with cgroups (if needed)
# Create /sys/fs/cgroup/cpu/limit group
echo 50000 > /sys/fs/cgroup/cpu/limit/cpu.cfs_quota_us
```

---

## Question 48: Process in Uninterruptible Sleep (D State)
**Scenario:** A process is stuck in "D" state. Cannot be killed. Server appears hung.

**Understanding:**
- D state = Process waiting for I/O (disk/network)
- Cannot be killed because kernel is waiting for hardware
- Usually caused by: NFS timeout, broken disk, network issue

**Diagnosis:**
```bash
# Find D state processes
ps aux | grep -E 'D|%CPU' | head -10
# Look for processes with 'D' in state column

# Check I/O wait
iostat -x 1 5  # Check disk I/O

# Check NFS mounts
mount | grep nfs
cat /proc/mounts | grep nfs

# Check disk health
smartctl -a /dev/sda
dmesg | grep -i error

# Check network
netstat -i
cat /proc/net/bonding/bond0
```

**Solutions:**
```bash
# If NFS issue:
# 1. Check NFS server
showmount -e <nfs-server>

# 2. Remount NFS with soft option (will fail instead of hang)
mount -o remount,soft,timeo=30 <nfs-server>:/share /mnt/nfs

# 3. If disk issue:
# Check cables, RAID status
cat /proc/mdstat
megacli -LDInfo -Lall -a0

# 4. Wait for I/O to complete (could take time)
# 5. If truly hung, may need reboot
```

---

## Question 49: Permission Denied Errors
**Scenario:** User can't access files/directories. Gets "Permission denied" even with correct ownership.

**Diagnosis:**
```bash
# Check file permissions
ls -la /path/to/file

# Check ownership
stat /path/to/file

# Check ACLs
getfacl /path/to/file

# Check parent directory permissions
ls -ld /parent/path

# Check user groups
groups <username>
id <username>

# Check SELinux context (RHEL/CentOS)
ls -Z /path/to/file
getenforce
sestatus
```

**Common Causes & Fixes:**

1. **Missing execute on directory:**
   ```bash
   chmod 755 /directory
   ```

2. **Missing read on file:**
   ```bash
   chmod 644 /file
   ```

3. **SELinux blocking (RHEL/CentOS):**
   ```bash
   # Temporarily disable (for testing)
   setenforce 0
   
   # Fix context
   restorecon /path/to/file
   chcon -t httpd_sys_content_t /path/to/file
   
   # Or add policy
   audit2allow -a < /var/log/audit/audit.log
   ```

4. **ACL overriding permissions:**
   ```bash
   # View extended ACLs
   getfacl /path
   
   # Remove ACL
   setfacl -b /path
   ```

---

## Question 50: Network Connection Refused
**Scenario:** Application can't connect to service on localhost:port.

**Diagnosis:**
```bash
# Check if port is listening
netstat -tlnp | grep <port>
ss -tlnp | grep <port>

# Check if service is running
systemctl status <service-name>

# Check firewall
iptables -L -n
ufw status
firewall-cmd --list-all

# Check if port is open
telnet localhost <port>
nc -zv localhost <port>
```

**Common Issues:**
```bash
# Service not bound to correct interface
# Check in config:
# bind-address=0.0.0.0 (all interfaces)
# vs
# bind-address=127.0.0.1 (localhost only)

# Firewall blocking
# For test, disable firewall temporarily
sudo systemctl stop ufw
# or
sudo iptables -I INPUT -p tcp --dport <port> -j ACCEPT

# SELinux blocking port (RHEL/CentOS)
semanage port -l | grep <service>
semanage port -a -t http_port_t -p tcp <port>
```

---

## Question 51: SSH Connection Timeout
**Scenario:** SSH connections are timing out. You can't access server.

**Troubleshooting (from another machine):**
```bash
# Check if server is reachable
ping <server-ip>

# Check port accessibility
nc -zv <server-ip> 22

# Check DNS resolution
nslookup <server-hostname>

# Check if firewall changed
# Access via IPMI/ILO/DRAC if available
```

**Common Causes:**
1. **Firewall rule changed**
2. **Port 22 blocked by provider**
3. **SSH service stopped**
4. **Network route changed**
5. **Too many connections (MaxStartups)**

**Recovery:**
```bash
# If you have physical access or IPMI:
# 1. Restart SSH service
sudo systemctl restart sshd

# 2. Check SSH config
sudo grep -E "Port|MaxStartups|ListenAddress" /etc/ssh/sshd_config

# 3. Check logs
sudo tail -f /var/log/auth.log
```

---

## Question 52: High Memory Usage but Plenty Available
**Scenario:** free shows high memory used, but applications claim they're running out of memory.

**Understanding Linux Memory:**
```bash
# Check detailed memory
free -h
cat /proc/meminfo

# Check for cached memory
# Linux uses free memory for cache (normal behavior)
# This is NOT memory leak
# Cache can be reclaimed if needed

# Actual available memory
cat /proc/meminfo | grep -E 'MemAvailable|MemFree|Cached|Buffers'

# Check for memory leak
# Look for increasing RSS over time
ps aux --sort=-rss | head -10
```

**Differentiate Cache vs Leak:**
```bash
# If cached memory keeps growing and never decreases = possible leak
# If memory = used - buffers - cached (low) = healthy

# Drop caches (temporary relief, not fix)
sync && echo 3 | sudo tee /proc/sys/vm/drop_caches

# Find leaking process
for i in $(seq 1 10); do 
  ps aux | grep <process> 
  sleep 10
done
# Look for growing RSS
```

---

## Question 53: Cron Jobs Not Running
**Scenario:** Cron job that should run every hour doesn't execute.

**Diagnosis:**
```bash
# Check cron service
systemctl status cron  # or crond

# Check user's crontab
crontab -l
sudo -u <user> crontab -l

# Check system crontabs
ls -la /etc/cron.d/
cat /etc/crontab

# Check logs
grep CRON /var/log/syslog
journalctl -u cron | tail -50

# Check if script is executable
ls -la /path/to/script.sh
file /path/to/script.sh
```

**Common Issues:**
```bash
# 1. Missing newline at end of crontab
# Wrong:
* * * * * /script.sh
# Correct:
* * * * * /script.sh
# (empty line at end required)

# 2. Wrong PATH
# Add PATH in crontab:
PATH=/usr/local/bin:/usr/bin:/bin

# 3. Environment not loaded
# Use absolute paths or source profile:
0 * * * * source /etc/profile && /script.sh

# 4. Script needs terminal (use ||)
0 * * * * /script.sh > /tmp/cron.log 2>&1
```

---

## Question 54: Service Won't Start After Reboot
**Scenario:** Service was working before reboot. Now it won't start.

**Diagnosis:**
```bash
# Check service status
systemctl status <service>
journalctl -u <service> -n 50

# Check boot logs
journalctl -b -1  # Previous boot
dmesg | tail -50

# Check dependencies
systemctl list-dependencies <service>

# Check if enabled
systemctl is-enabled <service>
```

**Common Causes:**
1. **Service not enabled**
   ```bash
   systemctl enable <service>
   systemctl is-enabled <service>
   ```

2. **Network dependency (for remote services)**
   ```bash
   # Add network-online.target dependency
   systemctl edit <service>
   # Add:
   [Unit]
   After=network-online.target
   Wants=network-online.target
   ```

3. **Service starts before dependencies**
   ```bash
   # Add dependency on database, etc.
   [Unit]
   After=postgresql.service
   Requires=postgresql.service
   ```

4. **Wrong working directory**
   ```bash
   # Check in unit file
   [Service]
   WorkingDirectory=/opt/app
   ```

---

## Question 55: Finding a File That Contains Specific Text
**Scenario:** You need to find all files containing "password" but it's a large server.

**Fast Search:**
```bash
# Search for text in files
grep -r "password" /var/www --include="*.php" -l

# Case insensitive
grep -ri "password" /var/www -l

# Using find with grep
find /home -type f -name "*.log" -exec grep -l "ERROR" {} \;

# Using ripgrep (faster)
rg "password" /var/www -l

# Search with context
grep -rn "password" /var/www --include="*.py" -A2 -B2
```

**Efficient Large Searches:**
```bash
# Use locate (index-based, very fast)
updatedb  # Update index first
locate "*.conf" | grep apache

# Search only recently modified files
find /var -mtime -7 -type f -name "*.log" | xargs grep "ERROR"

# Limit search depth
find / -maxdepth 3 -type f -name "*.conf"
```

---

## Question 56: Partition Full but Files Deleted
**Scenario:** Deleted files but partition still shows full. df -h and du don't match.

**Understanding:**
- Files may be held open by processes
- Deleted file still exists on disk until process closes it

**Diagnosis:**
```bash
# Find deleted but open files
lsof +L1  # Files deleted but still open

# Find processes holding deleted files
lsof 2>/dev/null | grep deleted

# Check for deleted temp files
ls -la /tmp | grep deleted

# Check /var/log
du -sh /var/log/*

# Check large packages or old kernels
dpkg -l | grep "^rc"  # Debian/Ubuntu
rpm -qa | grep kernel  # RHEL/CentOS
```

**Solutions:**
```bash
# Restart service to release file handles
systemctl restart <service>

# Or kill process holding deleted file
kill -9 <pid>

# Clear apt cache
sudo apt clean

# Remove old kernels (Ubuntu)
sudo apt autoremove --purge

# Clear journal logs
sudo journalctl --vacuum-time=7d
sudo journalctl --vacuum-size=500M
```

---

## Question 57: Systemd Service Hanging on Stop
**Scenario:** `systemctl stop` command is stuck. Service won't stop.

**Diagnosis:**
```bash
# Check service status
systemctl status <service>

# Check what systemctl is waiting for
ps aux | grep systemctl

# Check for child processes
pstree -p $(pgrep -f <service-name>)
```

**Forcing Stop:**
```bash
# Step 1: Try normal stop again
systemctl stop <service>

# Step 2: If still stuck, kill main process
kill -TERM $(cat /var/run/<service>.pid)
sleep 5

# Step 3: Kill all processes related to service
pkill -f <service-name>
sleep 2

# Step 4: Force kill
kill -9 $(pgrep -f <service-name>)

# Step 5: Clean up
rm /var/run/<service>.pid
rm /var/lock/subsys/<service>

# Step 6: Reset systemd state
systemctl reset-failed
systemctl daemon-reload
```

**Prevention:**
```ini
[Service]
TimeoutStopSec=10  # Force stop after 10 seconds
KillMode=mixed
KillSignal=SIGTERM
```

---

## Question 58: Time Zone and Time Issues
**Scenario:** Logs show wrong time. Application is confused about time.

**Diagnosis:**
```bash
# Check current time and timezone
date
timedatectl
cat /etc/timezone

# Check NTP sync
timedatectl status
chronyc sources
ntpdate -q pool.ntp.org
```

**Fixing:**
```bash
# Set timezone
sudo timedatectl set-timezone Asia/Kolkata
sudo ln -sf /usr/share/zoneinfo/Asia/Kolkata /etc/localtime

# Install and configure NTP
sudo apt install chrony  # Debian/Ubuntu
sudo yum install chrony  # RHEL/CentOS

# Manually sync time
sudo ntpdate -s pool.ntp.org
# or
sudo chronyc -a makestep

# For Docker containers, sync with host
# In docker-compose.yml
environment:
  - TZ=Asia/Kolkata
```

---

## Question 59: Loop Device / Device Mapper Issues
**Scenario:** "device or resource busy" when trying to unmount or remove device.

**Diagnosis:**
```bash
# Check what's using the device
lsof +D /mount/point
fuser -v /mount/point

# Check mount status
mount | grep <device>

# Check for dead mounts (stale NFS)
cat /proc/mounts | grep nfs

# Check device mapper
dmsetup ls
lsblk
```

**Solutions:**
```bash
# Lazy unmount (unmounts when not busy)
umount -l /mount/point

# Force unmount (dangerous, may cause data loss)
umount -f /mount/point

# If stuck NFS mount
umount -f /mnt/nfs
# or
kill -9 $(fuser -m /mnt/nfs)
umount /mnt/nfs

# Clean up stale NFS locks
# On server
rpcinfo -p | grep nfs
# On client
sudo rm -rf /var/lib/nfs/v4recovery/
```

---

## Question 60: Systemd Journal Corruption
**Scenario:** `journalctl` is extremely slow or shows errors.

**Diagnosis:**
```bash
# Check journal size
du -sh /var/log/journal
journalctl --disk-usage

# Check journal integrity
journalctl --verify

# Check for system.journal issues
file /var/log/journal/*/system.journal
```

**Fix:**
```bash
# Compact journal (reduce size)
journalctl --vacuum-size=100M

# Vacuum by time
journalctl --vacuum-time=7d

# Remove old journals
rm -rf /var/log/journal/<machine-id>/system@*.journal
rm -rf /var/log/journal/<machine-id>/user-*.slice@*.journal

# Recreate journal directory
mkdir /var/log/journal
systemctl restart systemd-journald

# If severely corrupted, delete and recreate
rm -rf /var/log/journal/*
systemctl restart systemd-journald
```

---

## Question 61: User Cannot Sudo
**Scenario:** User suddenly can't use sudo. "User is not in the sudoers file."

**Diagnosis:**
```bash
# Check sudo group membership
groups <username>
id <username>

# Check sudoers file
sudo cat /etc/sudoers
sudo ls -la /etc/sudoers.d/

# Check for LDAP/AD issues (if used)
getent group sudo
getent group wheel
```

**Fix (as root or via recovery mode):**
```bash
# If you have root access via another method:
# 1. Add user to sudo group
usermod -aG sudo <username>

# 2. Or add to wheel group (CentOS/RHEL)
usermod -aG wheel <username>

# 3. Edit sudoers file directly
# Run: visudo
# Add line: <username> ALL=(ALL:ALL) ALL

# Recovery mode fix (if locked out):
# Boot to recovery mode
# Mount filesystem rw
# usermod -aG sudo <username>
# reboot
```

---

## Question 62: Understanding and Fixing Load Average
**Scenario:** Server load average is 20 but CPU usage is only 30%. What's going on?

**Understanding:**
```
Load Average: 1, 5, 15 minute averages
Load = processes waiting for CPU or I/O

High load with low CPU = I/O bound workload
High load with high CPU = CPU bound workload
```

**Diagnosis:**
```bash
# Check load average
uptime
cat /proc/loadavg

# Find what processes are waiting
# I/O wait
iostat -x 1 5
iotop

# CPU load per core
mpstat -P ALL 1

# Blocked processes (waiting for I/O)
ps aux | awk '$8 ~ /D/ {print}'

# Check disk I/O
sar -d 1 5
```

**Common Causes:**
1. **High disk I/O** - Database, large file operations
2. **NFS/network storage slow**
3. **Swapping** - Not enough RAM
4. **I/O wait** - CPU waiting for disk

**Solutions:**
```bash
# If I/O bound:
# 1. Use faster disks (SSD)
# 2. Add more RAM to reduce swap
# 3. Optimize application I/O
# 4. Use ionice to lower priority of batch jobs

# Monitor swapping
vmstat 1
free -h
# If heavy swapping, add RAM or tune swappiness
echo 10 | sudo tee /proc/sys/vm/swappiness
```

---

## Question 63: Core Dump Configuration
**Scenario:** Application crashed but no core dump was created. Need to analyze crash.

**Diagnosis:**
```bash
# Check ulimit
ulimit -c  # Should show 'unlimited' or size

# Check core pattern
cat /proc/sys/kernel/core_pattern

# Check limits in systemd
systemctl show <service> | grep LimitCORE
```

**Configuration:**
```bash
# Temporary - set unlimited core dump size
ulimit -c unlimited

# Permanent - edit /etc/security/limits.conf
# Add:
* soft core unlimited
* hard core unlimited

# Set core pattern (with PID for uniqueness)
echo "/corefiles/core.%e.%p.%t" > /proc/sys/kernel/core_pattern

# For systemd services, edit unit file:
[Service]
LimitCORE=infinity
Environment="MALLOC_CHECK_=3"
```

**Testing:**
```bash
# Create test program that crashes
#include <stdlib.h>
int main() { abort(); }

# Compile and run
gcc -o test_crash test.c
./test_crash
ls -la core*

# Analyze core dump
gdb ./test_crash corefile
(gdb) bt  # backtrace
```

---

## Question 64: Network Interface Bonding
**Scenario:** Need to combine two network interfaces for higher throughput and redundancy.

**Setup:**
```bash
# Install bonding driver
modprobe bonding

# Create bond interface
cat > /etc/sysconfig/network-scripts/ifcfg-bond0 << 'EOF'
DEVICE=bond0
TYPE=Bond
NAME=bond0
BONDING_MASTER=yes
BOOTPROTO=none
ONBOOT=yes
IPADDR=192.168.1.100
NETMASK=255.255.255.0
GATEWAY=192.168.1.1
BONDING_OPTS="mode=active-backup miimon=100"
EOF

# Configure slave interfaces
cat > /etc/sysconfig/network-scripts/ifcfg-eth0 << 'EOF'
DEVICE=eth0
TYPE=Ethernet
BOOTPROTO=none
ONBOOT=yes
MASTER=bond0
SLAVE=yes
EOF

# Restart network
systemctl restart network
```

**Bonding Modes:**
- `mode=0` (balance-rr) - Round robin, all active
- `mode=1` (active-backup) - One active, one standby (recommended for reliability)
- `mode=2` (balance-xor) - Hash-based distribution
- `mode=4` (802.3ad) - LACP, requires switch support

---

## Question 65: Logrotate Configuration
**Scenario:** Log files are growing unbounded and filling disk.

**Configuration:**
```bash
# Check logrotate config
cat /etc/logrotate.conf
ls /etc/logrotate.d/

# Create custom config
cat > /etc/logrotate.d/myapp << 'EOF'
/var/log/myapp/*.log {
    daily              # Rotate daily (also: weekly, monthly)
    rotate 14          # Keep 14 days of logs
    missingok           # Don't error if file missing
    notifempty          # Don't rotate empty files
    compress            # Compress old logs (.gz)
    delaycompress       # Compress previous day's file
    create 0640 appuser appgroup  # Create new file with permissions
    postrotate
        systemctl reload myapp > /dev/null 2>&1 || true
    endscript
}
EOF

# Test configuration
logrotate -d /etc/logrotate.d/myapp

# Force rotation (for testing)
logrotate -f /etc/logrotate.d/myapp
```

**Common Patterns:**
```bash
# Large log file that needs special handling
/var/log/large-app.log {
    size 100M           # Rotate when file reaches 100MB
    rotate 5
    missingok
    notifempty
    compress
    create 0640 appuser appgroup
}

# Very active log - rotate more frequently
/var/log/active-app/*.log {
    hourly
    rotate 24
    size 10M
    compress
}
```

---

# ☁️ AZURE QUESTIONS (66-85)

## Question 66: Azure VM No Public IP After Stop/Start
**Scenario:** Azure VM stopped and started. Now it has different IP or no public IP.

**Understanding:**
- Basic tier: Public IP changes on stop/start (dynamic)
- Standard tier: IP persists but must be explicitly configured
- Static IPs must be created separately

**Solutions:**
```bash
# Azure CLI
# If using dynamic IP, it will change
# To make it static:
az network public-ip create \
  --resource-group myRG \
  --name myPublicIP \
  --allocation-method Static

# Associate with VM
az network nic ip-config update \
  --resource-group myRG \
  --nic-name myNic \
  --name ipConfig1 \
  --public-ip-address myPublicIP

# Or resize to get new IP (if dynamic)
az vm stop -g myRG -n myVM
az vm start -g myRG -n myVM
# New IP will be assigned
```

**Best Practice:**
```bash
# Create static public IP before VM
az network public-ip create \
  --resource-group myRG \
  --name myStaticPublicIP \
  --allocation-method Static

# Use in VM creation or attach to existing VM
```

---

## Question 67: Azure Bastion Not Working
**Scenario:** Can't connect to VM via Azure Bastion. Getting connection errors.

**Diagnosis:**
```bash
# Check Bastion resource
az network bastion show --resource-group myRG --name myBastion

# Check NSG on subnet
az network nsg show --resource-group myRG --name myNSG

# Check if Bastion is deployed correctly
# Via Portal: Bastion > Configuration > Check 'Enable Zero Trust'
```

**Common Issues:**

1. **NSG blocking port 443:**
   ```bash
   # Bastion requires 443 inbound on AzureBastionSubnet
   # Check NSG rules
   az network nsg rule list --nsg-name myNSG -o table
   
   # Allow if missing:
   az network nsg rule create \
     --resource-group myRG \
     --nsg-name myNSG \
     --name AllowBastion \
     --priority 100 \
     --protocol Tcp \
     --destination-port-range 443
   ```

2. **Wrong subnet:**
   ```bash
   # Bastion must be in dedicated subnet called AzureBastionSubnet
   az network vnet subnet create \
     --resource-group myRG \
     --vnet-name myVnet \
     --name AzureBastionSubnet \
     --address-prefix 10.1.254.0/24
   ```

---

## Question 68: Azure AD Application Registration
**Scenario:** Need to give CI/CD pipeline access to Azure resources. How to authenticate?

**Process:**
```bash
# 1. Register application in Azure AD
az ad app create \
  --display-name "my-ci-app" \
  --homepage "http://my-ci-app" \
  --identifier-uris "http://my-ci-app" \
  --password "StrongPassword123!"

# 2. Get application ID
az ad app list --display-name "my-ci-app"

# 3. Create service principal
az ad sp create-for-rbac \
  --name "http://my-ci-app" \
  --role Contributor \
  --scope "/subscriptions/<subscription-id>/resourceGroups/myRG"

# 4. Get credentials for pipeline
# Note: tenant, client_id (app_id), client_secret
```

**Using in GitHub Actions:**
```yaml
- name: Azure Login
  uses: azure/login@v1
  with:
    creds: ${{ secrets.AZURE_CREDENTIALS }}
# Where AZURE_CREDENTIALS is JSON:
# {
#   "clientId": "...",
#   "clientSecret": "...",
#   "subscriptionId": "...",
#   "tenantId": "..."
# }
```

---

## Question 69: Azure Key Vault Access Issues
**Scenario:** Application can't read secrets from Azure Key Vault. Getting "Forbidden" or "Access Denied" errors.

**Diagnosis:**
```bash
# Check access policies
az keyvault show --name myKeyVault --query permissions

# Check RBAC roles
az role assignment list --scope /subscriptions/<sub-id>/resourceGroups/myRG/providers/Microsoft.KeyVault/vaults/myKeyVault

# Test access
az keyvault secret list --name myKeyVault
```

**Common Issues & Fixes:**

1. **RBAC instead of Access Policy (new vaults):**
   ```bash
   # Grant Key Vault Secrets User role
   az role assignment create \
     --role "Key Vault Secrets User" \
     --scope "/subscriptions/<sub-id>/resourceGroups/myRG/providers/Microsoft.KeyVault/vaults/myKeyVault" \
     --assignee-object-id <user-or-sp-object-id>
   ```

2. **Old access policy model:**
   ```bash
   # Add access policy
   az keyvault set-policy \
     --name myKeyVault \
     --upn user@domain.com \
     --secret-permissions get list set delete
   ```

3. **Service principal needs time to propagate:**
   ```bash
   # Wait 1-2 minutes and retry
   # Or force sync
   az ad sp show --id <app-id>
   ```

---

## Question 70: Azure Storage Account Migration
**Scenario:** Need to migrate data from one storage account to another with zero downtime.

**Solutions:**

1. **AzCopy (Simple):**
   ```bash
   # Install AzCopy
   wget -q https://aka.ms/downloadazcopy-v10-linux
   tar -xf downloadazcopy-v10-linux
   sudo cp azcopy_linux_amd64_*/azcopy /usr/local/bin/

   # Copy between accounts (async, no delete)
   azcopy copy \
     "https://sourceaccount.blob.core.windows.net/cont1?sv=2020-08-06&se=2024-01-01T00:00:00Z&spr=https&sv=2020-08-06&ss=b&srt=co&sp=rl&sig=xxx" \
     "https://destaccount.blob.core.windows.net/cont1?sv=2020-08-06&se=2024-01-01T00:00:00Z&spr=https&sv=2020-08-06&ss=b&srt=co&sp=rl&sig=yyy" \
     --recursive

   # With sync (delete extras at destination)
   azcopy sync \
     "https://source.blob.core.windows.net/cont1?sig=xxx" \
     "https://dest.blob.core.windows.net/cont1?sig=yyy" \
     --delete-destination=true
   ```

2. **Azure Data Factory (For large/mission critical):**
   - Use Copy activity with transformation
   - Schedule with triggers
   - Monitor with dashboards

---

## Question 71: Azure Functions Not Triggering
**Scenario:** Azure Function with blob trigger isn't executing when files are uploaded.

**Diagnosis:**
```bash
# Check function app logs
az webapp log tail --resource-group myRG --name myFunctionApp

# Or use Application Insights
# In Azure Portal: Function App > Application Insights > Live Metrics

# Check blob trigger path
# Make sure pattern matches uploaded files
```

**Common Issues:**

1. **Wrong connection string:**
   ```csharp
   // function.json
   {
     "blobTrigger": "samples-workitems/{name}",
     "connection": "MyStorageAccount_STORAGE",  // Must match appsettings key
     "path": "samples-workitems/{name}"
   }
   
   // local.settings.json / App Settings
   {
     "MyStorageAccount_STORAGE": "DefaultEndpointsProtocol=https;AccountName=..."
   }
   ```

2. **Storage account firewal**l blocking Function:
   ```bash
   # Allow Functions to access storage
   az storage account network-rule add \
     --resource-group myRG \
     --account-name mystorage \
     --subnet <subnet-id> \
     --vnet-name myVnet
   ```

3. **Large blob not triggering (timeout):**
   ```json
   // host.json
   {
     "blobReactory": {
       "maxDegreeOfParallelism": 8,
       "thresholdForBatchImport": "100ms"
     },
     "functionTimeout": "10:00:00"
   }
   ```

---

## Question 72: Azure App Service HTTPS Only
**Scenario:** Need to force all traffic to HTTPS on Azure App Service.

**Configuration:**
```bash
# Enable HTTPS only via Azure CLI
az webapp update \
  --resource-group myRG \
  --name myAppService \
  --set httpsOnly=true

# Or via ARM template
{
  "type": "Microsoft.Web/sites",
  "properties": {
    "HttpsOnly": true
  }
}
```

**Using web.config (for Windows):**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <system.webServer>
    <rewrite>
      <rules>
        <rule name="HTTPS redirect" stopProcessing="true">
          <match url="(.*)" />
          <conditions>
            <add input="{HTTPS}" pattern="^OFF$" />
          </conditions>
          <action type="Redirect" url="https://{HTTP_HOST}/{R:1}" redirectType="Permanent" />
        </rule>
      </rules>
    </rewrite>
  </system.webServer>
</configuration>
```

**Using .htaccess (for Linux):**
```apache
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
```

---

## Question 73: Azure DevOps Pipeline Variable Groups
**Scenario:** Need to use same secrets across multiple pipelines without duplicating.

**Setup via CLI:**
```bash
# Create variable group
az pipelines variable-group create \
  --name "Production Secrets" \
  --organization https://dev.azure.com/myorg \
  --project myProject \
  --authorize false

# Add variables (non-secret)
az pipelines variable-group variable create \
  --group-id <group-id> \
  --name DB_NAME \
  --value mydatabase

# Add secret (will be encrypted)
az pipelines variable-group variable create \
  --group-id <group-id> \
  --name DB_PASSWORD \
  --secret true \
  --value "secretvalue"
```

**Using in Pipeline:**
```yaml
variables:
  - group: Production Secrets  # Reference group

steps:
  - bash: echo "Database: $(DB_NAME)"
  - bash: echo "Password: $(DB_PASSWORD)"  # Secret value
```

**Linking to Key Vault:**
```yaml
# In pipeline YAML or via UI:
variables:
  - group: Production Secrets
  - keyVault: myKeyVault
    secret: mySecretFromVault
```

---

## Question 74: Azure Container Instance Networking
**Scenario:** Need Azure Container Instance to access resources in a VNet.

**Configuration:**
```bash
# Create container in VNet
az container create \
  --resource-group myRG \
  --name mycontainer \
  --image myimage:latest \
  --vnet myVnet \
  --subnet mySubnet \
  --ip-address public \
  --dns-name-label mycontainer-unique

# Or without public IP (private VNet only)
az container create \
  --resource-group myRG \
  --name mycontainer \
  --image myimage:latest \
  --vnet myVnet \
  --subnet mySubnet
```

**Accessing from Another Service:**
```bash
# Get container IP
az container show \
  --resource-group myRG \
  --name mycontainer \
  --query ipAddress.ip

# From App Service, use VNet integration
az webapp vnet-integration add \
  --resource-group myRG \
  --name myAppService \
  --vnet myVnet \
  --subnet mySubnet
```

---

## Question 75: Azure Monitor Alerts Not Firing
**Scenario:** Created metric alert but it's not triggering even though metric exceeds threshold.

**Diagnosis:**
```bash
# Check alert rule status
az monitor alert list --resource-group myRG

# Check alert history
az monitor alert show --resource-group myRG --name myAlert

# Verify metric data
az monitor metrics query \
  --resource "/subscriptions/<sub-id>/resourceGroups/myRG/providers/Microsoft.Compute/virtualMachines/myVM" \
  --metric "Percentage CPU" \
  --interval PT1M
```

**Common Issues:**

1. **Evaluation frequency mismatch:**
   ```bash
   # Alert may evaluate every 1 minute but require 5 minutes above threshold
   # Create alert with correct settings
   
   # In ARM template:
   "evaluationFrequency": "PT1M",      # Check every minute
   "windowSize": "PT5M"                # Over 5 minute window
   "condition": {
     "threshold": 80,
     "operator": "GreaterThan",
     "numberOfEvaluationPeriods": 1    # 1 of 5 periods must exceed
   }
   ```

2. **Not enough history:**
   - New metrics need time to accumulate
   - Wait 10-15 minutes for first evaluation

3. **Wrong scope:**
   - Check resource filter
   - Verify resource exists and emits metric

---

## Question 76: Azure Resource Lock Removal
**Scenario:** Need to delete resource but it's locked. Getting "cannot delete resource group" error.

**Diagnosis:**
```bash
# List locks on resource or resource group
az lock list --resource-group myRG
az lock list --resource /subscriptions/<sub-id>/resourceGroups/myRG/providers/Microsoft.Storage/storageAccounts/myAccount

# Check lock type
# CanDelete - lock allows deletion
# NotScoped - lock on parent scope
```

**Options:**

1. **If you have owner access:**
   ```bash
   # Delete lock
   az lock delete --resource-group myRG --name myLock
   # or
   az lock delete --id /subscriptions/<sub-id>/resourceGroups/myRG/providers/Microsoft.Authorization/locks/myLock
   
   # Or remove all locks
   az lock delete --resource-group myRG
   ```

2. **If you don't have permission:**
   - Request owner to remove lock
   - Escalate through management chain
   - Document the need

3. **Preventaive - use Bicep for lock management:**
   ```bicep
   resource myLock 'Microsoft.Authorization/locks@2020-03-01' = {
     scope: resourceGroup
     name: 'preventDelete'
     properties: {
       level: 'CanNotDelete'
       notes: 'Critical resources - do not delete'
     }
   }
   ```

---

## Question 77: Azure Private DNS Zone Configuration
**Scenario:** Azure resources can't resolve DNS names within VNet.

**Setup:**
```bash
# Create private DNS zone
az network private-dns zone create \
  --resource-group myRG \
  --name mydomain.com

# Link to VNet
az network private-dns link vnet create \
  --resource-group myRG \
  --name myLink \
  --zone-name mydomain.com \
  --virtual-network myVnet \
  --registration-enabled false

# Add A record
az network private-dns record-set a create \
  --resource-group myRG \
  --zone-name mydomain.com \
  --name app-server \
  --ttl 300

az network private-dns record-set a add-record \
  --resource-group myRG \
  --zone-name mydomain.com \
  --record-set-name app-server \
  --ipv4-address 10.1.0.50
```

**Auto-registration with Private Link:**
```bash
# Create private endpoint with auto-registration
az network private-endpoint create \
  --resource-group myRG \
  --name myEndpoint \
  --subnet mySubnet \
  --private-connection-resource-id /subscriptions/<sub-id>/.../storageAccounts/myaccount \
  --group-id blob \
  --connection-name myConnection \
  --includeDnsZoneRegistration true
```

---

## Question 78: Azure CDN Custom Domain HTTPS
**Scenario:** Azure CDN shows "not secure" for custom domain. Need HTTPS certificate.

**Configuration:**
```bash
# Check CDN endpoint
az cdn endpoint show \
  --resource-group myRG \
  --profile-name myCDN \
  --name myEndpoint

# Enable custom domain HTTPS (Azure-managed certificate)
az cdn custom-domain create \
  --resource-group myRG \
  --profile-name myCDN \
  --endpoint-name myEndpoint \
  --name www.mydomain.com \
  --custom-domain-host-name www.mydomain.com

# Enable HTTPS (free Azure-managed cert)
az cdn custom-domain enable-https \
  --resource-group myRG \
  --profile-name myCDN \
  --endpoint-name myEndpoint \
  --name www.mydomain.com \
  --user-cert-group-id <existing-resource-group-for-cert>
```

**Using Your Own Certificate:**
```bash
# Upload to Key Vault first
az keyvault certificate import \
  --vault-name myKeyVault \
  --name myCert \
  --file certificate.crt

# Then use for CDN
az cdn custom-domain enable-https \
  --resource-group myRG \
  --profile-name myCDN \
  --endpoint-name myEndpoint \
  --name www.mydomain.com \
  --certificate-source KeyVault \
  --vault-name myKeyVault \
  --secret-name myCertSecret
```

---

## Question 79: Azure Policy Enforcement
**Scenario:** Need to enforce that all storage accounts must have firewall enabled.

**Creating Policy:**
```bash
# Create policy definition
az policy definition create \
  --name 'storage-network-rules' \
  --display-name 'Storage accounts must have network rules' \
  --description 'This policy ensures storage accounts restrict network access' \
  --mode Indexed \
  --rules '{
    "if": {
      "field": "type",
      "equals": "Microsoft.Storage/storageAccounts"
    },
    "then": {
      "effect": "Deny",
      "details": {
        "field": "Microsoft.Storage/storageAccounts/networkAcls.defaultAction",
        "notEquals": "Deny"
      }
    }
  }'

# Assign to resource group
az policy assignment create \
  --name 'deny-storage-public-network' \
  --scope /subscriptions/<sub-id>/resourceGroups/myRG \
  --policy 'storage-network-rules'
```

**Checking Compliance:**
```bash
# List non-compliant resources
az policy state list \
  --resource-group myRG \
  --query "[?contains(policyAssignmentId, 'storage-network-rules')]"

# Get compliance summary
az policy state summarize --resource-group myRG
```

---

## Question 80: Azure Logic App Integration Issues
**Scenario:** Logic App that should trigger on file upload isn't firing.

**Diagnosis:**
```bash
# Check Logic App runs
az logic workflow run list \
  --resource-group myRG \
  --name myLogicApp \
  --query "[?contains(createTime, '2024-')]" -o table

# Get specific run details
az logic workflow run show \
  --resource-group myRG \
  --name myLogicApp \
  --run-id <run-id>

# Check trigger history
# Via Portal: Logic App > Workflow > Runs History
```

**Common Issues:**

1. **Connection string wrong:**
   - Check connector configuration
   - Recreate connection if expired

2. **Trigger misconfigured:**
   ```json
   {
     "triggers": {
       "When_a_blob_is_added_or_modified": {
         "splitOn": "@triggerBody()?['path']",
         "recurrence": {
           "interval": 1,
           "frequency": "Minute"
         }
       }
     }
   }
   ```

3. **Connector needs permissions:**
   - Re-authenticate Office 365, Azure Blob, etc.
   - Portal > Logic App > Connections > Fix

---

## Question 81: Azure Service Bus Message Not Delivering
**Scenario:** Messages sent to Service Bus queue aren't being consumed by subscribers.

**Diagnosis:**
```bash
# Check queue status
az servicebus queue show \
  --resource-group myRG \
  --namespace-name myNamespace \
  --name myQueue \
  --query "{activeMsgCount:activeMessageCount, deadLetterCount:deadLetterMessageCount}"

# Get message counts over time
az monitor metrics list \
  --resource /subscriptions/<sub-id>/resourceGroups/myRG/providers/Microsoft.ServiceBus/namespaces/myNamespace \
  --metric "Active Messages"

# Check dead letter queue
az servicebus queue show \
  --resource-group myRG \
  --namespace-name myNamespace \
  --name myQueue \
  --query properties.deadLetteringDetails
```

**Common Causes:**
1. **No active listener** - No application consuming messages
2. **Filter mismatch** - Subscription filter not matching messages
3. **Message expired** - TTL exceeded
4. **Duplicate detection** - DuplicateId rejected
5. **Message locked** - Peek-lock without settle

**Fix:**
```bash
# Increase TTL
az servicebus queue update \
  --resource-group myRG \
  --namespace-name myNamespace \
  --name myQueue \
  --default-message-time-to-live P7D  # 7 days

# Purge dead letter queue
az servicebus queue update \
  --resource-group myRG \
  --namespace-name myNamespace \
  --name myQueue \
  --enable-dead-lettering-on-message-expiration true
```

---

## Question 82: Azure Cost Management Alerts
**Scenario:** Need to alert when monthly Azure spend exceeds budget.

**Configuration:**
```bash
# Create budget
az consumption budget create \
  --budget-name monthly-budget \
  --resource-group myRG \
  --start-date 2024-01-01 \
  --end-date 2024-12-31 \
  --amount 1000 \
  --time-grain Monthly \
  --filters resource-groups

# Add alert with email action
az consumption budget create \
  --budget-name monthly-budget \
  --resource-group myRG \
  --start-date 2024-01-01 \
  --end-date 2024-12-31 \
  --amount 1000 \
  --time-grain Monthly \
  --notification-key alert-80 \
  --notification-threshold 0.8 \
  --notification-enabled true

# Add Action Group (for automated response)
az monitor action-group create \
  --name budget-alerts \
  --resource-group myRG \
  --short-name budgetAlert \
  --email email@domain.com
```

**Using Budget API with Logic App:**
```json
{
  "type": "Microsoft.Consumption/budgets",
  "apiVersion": "2021-10-01",
  "name": "monthly-budget",
  "properties": {
    "amount": 1000,
    "timeGrain": "Monthly",
    "timePeriod": {
      "startDate": "2024-01-01",
      "endDate": "2024-12-31"
    },
    "notifications": {
      "80Percent": {
        "enabled": true,
        "threshold": 80,
        "locale": "en-us",
        "contactEmails": ["email@domain.com"]
      }
    }
  }
}
```

---

## Question 83: Azure Virtual Machine Scale Set Update
**Scenario:** Need to update application on 100 VMSS instances with rolling update.

**Configuration:**
```bash
# Create update policy
az vmss update \
  --resource-group myRG \
  --name myScaleSet \
  --set upgradePolicy.mode=Manual

# Or rolling with auto-upgrade
az vmss update \
  --resource-group myRG \
  --name myScaleSet \
  --set upgradePolicy.mode=Automatic

# Configure rolling upgrade settings
az vmss update \
  --resource-group myRG \
  --name myScaleSet \
  --set upgradePolicy.rollingUpgradePolicy.maxBatchInstancePercent=20 \
  --set upgradePolicy.rollingUpgradePolicy.maxUnhealthyInstancePercent=5 \
  --set upgradePolicy.rollingUpgradePolicy.pauseTimeBetweenBatches=PT5M
```

**Zero-downtime update:**
```json
{
  "upgradePolicy": {
    "mode": "Rolling",
    "rollingUpgradePolicy": {
      "maxBatchInstancePercent": 20,
      "maxUnhealthyInstancePercent": 10,
      "maxUnhealthyUpgradedInstancePercent": 30,
      "pauseTimeBetweenBatches": "PT5M"
    }
  }
}
```

**Manual update:**
```bash
# Upgrade specific instances
az vmss update-instances \
  --resource-group myRG \
  --name myScaleSet \
  --instance-ids 1 2 3

# Or manually reimage for full refresh
az vmss reimage \
  --resource-group myRG \
  --name myScaleSet \
  --instance-id 4
```

---

## Question 84: Azure Kubernetes Service (AKS) Monitoring
**Scenario:** Need to monitor AKS cluster health and set up alerts for pod failures.

**Setup:**
```bash
# Enable monitoring (Azure Monitor for containers)
az aks enable-addons \
  --resource-group myRG \
  --name myAKS \
  --addons monitoring

# Create Log Analytics workspace
az monitor log-analytics workspace create \
  --resource-group myRG \
  --workspace-name myWorkspace

# Get workspace ID for queries
az monitor log-analytics workspace show \
  --resource-group myRG \
  --workspace-name myWorkspace \
  --query customerId

# Run sample queries
# Pod restarts in last hour
Perf
| where ObjectName == "K8SContainer"
| where CounterName == " Restart Count"
| where TimeGenerated > ago(1h)
| summarize Restarts = sum(CounterValue) by ContainerName, bin(TimeGenerated, 1h)
```

**Alert Rule:**
```bash
# Alert on pod crashes
az monitor scheduled-query create \
  --name "HighPodRestartAlert" \
  --resource-group myRG \
  --condition "count | where _ResourceId contains '/subscriptions/<sub>/resourcegroups/myRG/providers/Microsoft.ContainerService/managedClusters/myAKS'" \
  --condition-operator GreaterThan \
  --condition-threshold 10 \
  --condition-time-aggregation Count \
  --condition-time-grain PT5M \
  --description "Pods restarting too frequently" \
  --target-resource-group myRG
```

---

## Question 85: Azure Site Recovery Failover
**Scenario:** Primary region is down. Need to failover to secondary region.

**Pre-check:**
```bash
# Check replication health
az site-recovery replication-status list \
  --resource-group myRG \
  --vault-name myVault

# Check recovery point
az site-recovery replication-protection-container-mapping list \
  --resource-group myRG \
  --vault-name myVault \
  --fabric-name primaryRegion \
  --protection-container-name primaryContainer

# Verify network mapping
az site-recovery network-mapping list \
  --resource-group myRG \
  --vault-name myVault
```

**Failover Process:**
```bash
# 1. Test failover (no impact to production)
az site-recovery protection-container-mapping initiate-test-failover \
  --resource-group myRG \
  --vault-name myVault \
  --fabric-name secondaryRegion \
  --protection-container-name secondaryContainer \
  --recovery-plan-name myPlan

# 2. Clean up test
az site-recovery protection-container-mapping cleanup-test-failover \
  --resource-group myRG \
  --vault-name myVault

# 3. Actual failover (when primary is down)
az site-recovery protection-container-mapping initiate-failover \
  --resource-group myRG \
  --vault-name myVault \
  --fabric-name secondaryRegion \
  --protection-container-name secondaryContainer \
  --recovery-plan-name myPlan \
  --direction PrimaryToRecovery

# 4. Commit after verification
az site-recovery replication-policy update \
  --resource-group myRG \
  --vault-name myVault \
  --policy-name myPolicy \
  --commit-failover
```

---

# 📦 GIT & GITHUB QUESTIONS (86-100)

## Question 86: Accidentally Committed to Wrong Branch
**Scenario:** You committed changes to `main` instead of `feature-branch`. How do you fix this?

**Solutions:**

**Option 1: Reset the branch (if nothing pushed)**
```bash
# Check current state
git status
git log --oneline -5

# Reset main to previous commit
git checkout main
git reset --hard HEAD~1  # Go back 1 commit

# Cherry-pick the commit to feature branch
git checkout feature-branch
git cherry-pick main@{1}  # or use commit hash
# OR
git cherry-pick <commit-hash-from-main>
```

**Option 2: Revert (if changes are already public)**
```bash
# On main, create a new commit that reverts the bad one
git checkout main
git revert <commit-hash>

# Cherry-pick to feature branch
git checkout feature-branch
git cherry-pick <commit-hash>
```

**Option 3: Move commit to correct branch (using reflog)**
```bash
# Find the commit
git reflog
# Output might show:
# abc1234 HEAD@{0}: commit: My changes

# Create branch from that commit
git branch feature-branch abc1234

# Reset main
git checkout main
git reset --hard HEAD~1
```

---

## Question 87: Merge Conflicts in Multiple Files
**Scenario:** You need to merge a 50-commit branch and there are conflicts in 15 files.

**Process:**
```bash
# Start merge
git checkout main
git merge feature-branch

# If conflicts occur, Git will list them
# Files with conflicts:
git diff --name-only --diff-filter=U

# Resolve all conflicts manually
# Option 1: Accept all theirs (changes from feature branch)
git checkout --theirs .
git add .

# Option 2: Accept all ours (changes from main)
git checkout --ours .
git add .

# Option 3: Manual merge
# Edit conflicting files, remove <<<, ===, >>> markers

# After resolving all files
git add .
git commit -m "Merge feature-branch with conflict resolution"
```

**Using mergetool for easier resolution:**
```bash
# Configure mergetool
git config merge.tool vscode
git config mergetool.vscode.cmd 'code --wait $MERGED'

# Open mergetool
git mergetool

# After resolution, continue
git add .
git commit
```

**For large merges, resolve file by file:**
```bash
# List conflicts
git diff --name-only --diff-filter=U > conflicts.txt

# For each file, choose strategy
for file in $(cat conflicts.txt); do
  echo "Resolving: $file"
  # Choose: --ours, --theirs, or manually edit
  git checkout --theirs "$file"
  git add "$file"
done

git commit -m "Merged feature-branch (resolved $(wc -l < conflicts.txt) conflicts)"
```

---

## Question 88: Rebasing Without Losing Changes
**Scenario:** You need to rebase your feature branch onto latest main, but you're worried about losing work.

**Safest Process:**
```bash
# 1. Ensure all work is committed (no uncommitted changes)
git status

# 2. Create backup branch
git branch backup-feature

# 3. Start rebase
git checkout feature-branch
git rebase main

# 4. If conflict occurs during rebase:
# Resolve conflict, then:
git add <conflicted-file>
git rebase --continue

# 5. If something goes wrong, restore from backup
git checkout feature-branch
git reset --hard backup-feature

# 6. After successful rebase, delete backup (optional)
git branch -D backup-feature
```

**Interactive rebase for cleanup:**
```bash
# Before pushing, clean up commits
git rebase -i HEAD~5

# In editor, you can:
# pick = use commit as-is
# reword = change commit message
# squash = combine with previous
# drop = remove commit

# Example:
pick abc1234 Fix login bug
squash def5678 Fix another bug
pick ghi9012 Add tests

# Result: 2 commits instead of 3
```

---

## Question 89: Git LFS Migration
**Scenario:** Repository is huge due to large files. Need to migrate to Git LFS.

**Setup and Migration:**
```bash
# Install Git LFS
git lfs install

# Track large file types
git lfs track "*.psd"
git lfs track "*.zip"
git lfs track "images/*"
git lfs track "videos/*"
git lfs track "*.iso"

# Add .gitattributes
git add .gitattributes

# Convert existing history (large file in old commits)
# Option 1: Use git lfs migrate (rewrites history)
git lfs migrate import --include="*.psd,*.zip,videos/*"

# Option 2: Filter large files from history (aggressive)
git filter-branch --tree-filter 'git lfs track "*.psd"' HEAD

# Push LFS objects
git push origin main
git push --force-with-lease origin main  # If rewrote history
```

**Managing LFS Quota:**
```bash
# Check LFS usage
git lfs status

# Check GitHub LFS usage
gh api repos/OWNER/REPO | jq '.plan'

# In .gitconfig
[lfs]
  storage = 5G
```

---

## Question 90: Submodule Not Updating
**Scenario:** Submodule shows old commit. Changes in submodule repo aren't appearing.

**Diagnosis and Fix:**
```bash
# Check submodule status
git submodule status

# Check if on correct commit
cd path/to/submodule
git log -1 --oneline
# vs
git ls-tree HEAD path/to/submodule

# Update submodule to latest
cd path/to/submodule
git fetch origin
git checkout main
git pull origin main

# Go back to parent repo
cd ../..
git add path/to/submodule
git commit -m "Update submodule to latest"

# Or update all submodules at once
git submodule update --remote --merge

# Or init and update
git submodule update --init --recursive
```

**Cloning with Submodules:**
```bash
# Clone and init submodules
git clone --recurse-submodules https://github.com/org/repo.git

# Or if already cloned
git submodule update --init --recursive
```

---

## Question 91: GitHub Actions Secrets Not Accessible
**Scenario:** GitHub Actions workflow can't access secrets. Build failing with empty variable.

**Diagnosis:**
```yaml
# Check if secret is correctly referenced
# Wrong:
- name: Use secret
  run: echo ${{ secrets.SECRET_NAME }}

# Correct:
- name: Use secret  
  run: echo "${{ secrets.SECRET_NAME }}"
```

**Common Issues:**

1. **Secret not added to repository:**
   - Go to: Settings > Secrets and variables > Actions
   - Add secret with exact name used in workflow

2. **Environment mismatch:**
   ```yaml
   # If secret is for 'production' environment
   jobs:
     build:
       environment: production  # Must match!
       steps:
         - run: echo "${{ secrets.DB_PASSWORD }}"
   ```

3. **Organization secret not shared:**
   - Organization admin must allow access to repository
   - Or use workflow from different action

4. **Branch protection blocking:**
   - Secrets may only be available for specific branches
   - Check environment protection rules

**Debug Workflow:**
```yaml
- name: Debug secrets
  run: |
    echo "Secret exists: ${{ secrets.MY_SECRET != '' }}"
    # Never echo secret value!
    echo "Length: ${{ secrets.MY_SECRET.length }}"
```

---

## Question 92: Git Hook for Pre-commit Validation
**Scenario:** Need to ensure code quality checks pass before commit is allowed.

**Creating Hook:**
```bash
# Create pre-commit hook
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/bash

echo "Running pre-commit checks..."

# 1. Check for console.log/debugger statements
if git diff --cached | grep -E "console\.log|debugger" > /dev/null 2>&1; then
  echo "ERROR: Found console.log or debugger in staged files"
  echo "Remove these before committing:"
  git diff --cached | grep -E "console\.log|debugger" | head -5
  exit 1
fi

# 2. Run linting
if ! npm run lint; then
  echo "Linting failed. Fix errors before committing."
  exit 1
fi

# 3. Run tests (fast ones only)
if ! npm run test:unit; then
  echo "Unit tests failed. Fix errors before committing."
  exit 1
fi

# 4. Check file size (prevent large files)
MAX_SIZE=500000  # 500KB
for file in $(git diff --cached --name-only); do
  size=$(stat -f%z "$file" 2>/dev/null || stat -c%s "$file")
  if [ "$size" -gt "$MAX_SIZE" ]; then
    echo "ERROR: $file is larger than 500KB"
    exit 1
  fi
done

echo "All checks passed!"
exit 0
EOF

chmod +x .git/hooks/pre-commit
```

**For shared hooks, use Husky:**
```bash
npm install husky --save-dev
npx husky install

# Add hook
npx husky add .husky/pre-commit "npm run lint && npm run test:unit"
```

---

## Question 93: Stash Changes When Switching Branches
**Scenario:** Need to switch branches but have uncommitted changes that will conflict.

**Solutions:**

**Option 1: Git stash (temporary storage)**
```bash
# Save current changes
git stash save "Work in progress"

# Switch branch
git checkout other-branch

# Do work...

# Switch back
git checkout my-branch

# Restore stashed changes
git stash pop  # Apply and remove from stash
# OR
git stash apply  # Apply but keep in stash
```

**Option 2: Stash specific files**
```bash
# Stash only specific files
git stash push -m "partial changes" -- src/index.js src/utils.js

# Stash including untracked files
git stash -u

# Stash including ignored files
git stash -a
```

**Option 3: Create temporary commit**
```bash
# Commit on current branch (can be amended later)
git add .
git commit -m "WIP: temporary commit"

# Switch branches, do work...

# Return and amend when done
git checkout my-branch
git commit --amend --no-edit
```

---

## Question 94: Git blame Shows Wrong Author
**Scenario:** `git blame` shows you as author for code you didn't write (rewritten history).

**Understanding:**
- Git blame shows authorship based on last person who touched the line
- After rebase/filter-branch, author changes
- Original author info may be lost if history was rewritten incorrectly

**Solutions:**

1. **Check original author with Rerere/Git notes:**
   ```bash
   # Show author info including email
   git blame --line-porcelain file.js | grep "^author "
   
   # Show date
   git blame --line-porcelain file.js | grep "^author-time "
   ```

2. **Check commit author (even after rebase):**
   ```bash
   # Show who actually committed (may differ from author)
   git blame --line-porcelain file.js | grep "^committer "
   
   # Check commit info
   git log --format="%an <%ae>" -- file.js
   ```

3. **Use `--ignore-rev` for blame:**
   ```bash
   # Mark cosmetic commits as ignorable
   git config blame.ignoreRevsFile .git-blame-ignore-revs
   
   # Then:
   git blame file.js
   # Cosmetic commits won't show as authors
   ```

**Preventive - Never force push after rewriting history:**
```bash
# Use --force-with-lease instead of --force
git push --force-with-lease origin main
# This will fail if someone else pushed since your last fetch
```

---

## Question 95: GitHub PR Review Request
**Scenario:** PR needs review from specific team members but CODEOWNERS isn't being used correctly.

**Understanding CODEOWNERS:**
```bash
# .github/CODEOWNERS file
# Syntax:
# path pattern  owners

# Example:
# All backend files need backend team review
/backend/** @org/backend-team

# All files need at least one admin
* @org/admins

# Specific file types
*.md @org/docs-team
*.sql @org/dba-team

# Nested paths
/apps/web/src/** @org/web-team @org/ui-team
```

**Manual Review Request:**
```bash
# Via GitHub CLI
gh pr review <pr-number> --approve  # Approve
gh pr review <pr-number> --request-review --team @org/backend-team

# Add specific reviewer
gh pr edit <pr-number> --add-reviewer username

# Remove reviewer
gh pr edit <pr-number> --remove-reviewer username
```

**Branch Protection with Reviews:**
```yaml
# .github/workflows/review-check.yml
name: PR Review Check
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Check required reviewers
        run: |
          REQ_REVIEWERS=$(gh api repos/${{ github.repository }}/pulls/${{ github.event.pull_request.number }}/requested_reviewers | jq '.users | length')
          if [ "$REQ_REVIEWERS" -lt 1 ]; then
            echo "ERROR: No reviewers requested"
            exit 1
          fi
```

---

## Question 96: Squash Multiple Commits via CLI
**Scenario:** Have 10 small commits that should be one clean commit for merge.

**Process:**
```bash
# Interactive rebase
git rebase -i HEAD~10

# Editor will show:
# pick abc123 Commit 1
# pick def456 Commit 2
# pick ghi789 Commit 3
# pick jkl012 Commit 4
# ... (10 commits total)

# Change to:
# pick abc123 Commit 1
# squash def456 Commit 2
# squash ghi789 Commit 3
# squash jkl012 Commit 4
# squash mno345 Commit 5
# squash pqr678 Commit 6
# squash stu901 Commit 7
# squash vwx234 Commit 8
# squash yza567 Commit 9
# squash bcd890 Commit 10

# Save and close editor
# New editor will ask for combined commit message
# Write clean message, save, close

# Result: All 10 commits become 1
```

**Alternative: Use `--squash` option:**
```bash
# Create squash commit (doesn't change history)
git checkout main
git merge --squash feature-branch
# All commits combined, ready to commit as one

git commit -m "feat: Complete feature implementation"
```

**Amend after push (if already pushed):**
```bash
# If you need to modify the squash commit
git commit --amend
git push --force-with-lease origin feature-branch
```

---

## Question 97: GitHub Actions Reusable Workflows
**Scenario:** Multiple repositories need same deployment process. Don't want to duplicate workflow files.

**Creating Reusable Workflow:**
```yaml
# .github/workflows/deploy.yml (in shared repo)
name: Reusable Deploy Workflow

on:
  workflow_call:
    inputs:
      environment:
        required: true
        type: string
      image-tag:
        required: true
        type: string
    secrets:
      AZURE_CREDENTIALS:
        required: true

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}
    steps:
      - uses: actions/checkout@v4
      
      - name: Azure Login
        uses: azure/login@v1
        with:
          creds: ${{ secrets.AZURE_CREDENTIALS }}
      
      - name: Deploy to ${{ inputs.environment }}
        run: |
          echo "Deploying ${{ inputs.image-tag }} to ${{ inputs.environment }}"
          az containerapp update \
            --resource-group myRG \
            --name myApp \
            --image myregistry.azurecr.io/app:${{ inputs.image-tag }}
```

**Using Reusable Workflow:**
```yaml
# .github/workflows/production.yml (in consuming repo)
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  deploy:
    uses: organization/shared-workflows/.github/workflows/deploy.yml@v1.2.0
    with:
      environment: production
      image-tag: ${{ github.sha }}
    secrets:
      AZURE_CREDENTIALS: ${{ secrets.AZURE_CREDENTIALS }}
```

---

## Question 98: .gitignore Not Working
**Scenario:** Added files to .gitignore but they're still being tracked.

**Understanding:**
- .gitignore only works for UNTRACKED files
- Once a file is tracked, ignoring it won't stop tracking
- Must unstage and remove from history

**Fix:**
```bash
# Check if file is already tracked
git status --ignored
git ls-files | grep "pattern-to-find"

# Remove from tracking (but keep file)
git rm --cached <file>
git rm -r --cached <folder/

# Commit the removal
git commit -m "Stop tracking <file>"

# Now add to .gitignore
echo "<file>" >> .gitignore
git add .gitignore
git commit -m "Update gitignore"
```

**Clear Git's ignore cache:**
```bash
# After updating .gitignore, clear cache
git rm -r --cached .
git add .
# This forces re-evaluation of all .gitignore rules
```

**Check .gitignore syntax:**
```
# Comments
*.log           # Ignore all .log files
!error.log      # EXCEPT this one
folder/         # Ignore folder
/Folder         # Ignore only at root
**/temp         # Ignore anywhere
```

---

## Question 99: GitHub Actions Self-hosted Runner Issues
**Scenario:** Self-hosted runner is showing as offline or not picking up jobs.

**Diagnosis:**
```bash
# Check runner service logs
# Windows: Check Services > GitHub Actions Runner
# Linux: 
sudo journalctl -u actions.runner.* -n 50

# Check runner config
cat ~/.actions-runner/.runner

# Test connection
cd ~/.actions-runner
./config.sh show

# Check if PAT is valid
curl -L https://api.github.com/repos/<org>/<repo> \
  -H "Authorization: Bearer <your-token>"
```

**Common Issues:**

1. **Runner service not running:**
   ```bash
   # Linux
   sudo ./svc.sh install
   sudo ./svc.sh start
   sudo ./svc.sh status
   
   # Windows (as admin)
   .\run.cmd --startuptype auto
   ```

2. **Network issues:**
   ```bash
   # Check if runner can reach GitHub
   curl -I https://github.com
   curl -I https://pipelines.actions.githubusercontent.com
   
   # If behind proxy, configure
   ./config.sh --url <repo-url> --token <token> --proxy <proxy-url>
   ```

3. **Labels mismatch:**
   ```yaml
   # Job specifies labels that runner doesn't have
   jobs:
     build:
       runs-on: [self-hosted, linux, my-label]
   ```

4. **Runner group permissions:**
   - Organization settings > Actions > Runner groups
   - Add runner to correct group
   - Ensure group is allowed for workflow

---

## Question 100: Cleaning Up GitHub Repository Size
**Scenario:** Repository is over 5GB and GitHub is warning about quota. Need to reduce size.

**Diagnosis:**
```bash
# Find largest files
git rev-list --objects --all | \
  git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' | \
  sed -n 's/^blob //p' | \
  sort -u -k2,2n | \
  tail -20

# Check for large file history
git log --all --oneline -- Objects | head -20

# Check packfile size
git gc
ls -lah .git/objects/pack/
```

**Solutions:**

1. **Remove from history:**
   ```bash
   # Use BFG Repo-Cleaner (faster than git-filter-branch)
   java -jar bfg.jar --strip-blobs-bigger-than 100M --delete-files "*.psd"

   # Or use git-filter-branch
   git filter-branch --tree-filter 'rm -f large-file.zip' HEAD
   ```

2. **Convert to Git LFS:**
   ```bash
   git lfs install
   git lfs track "*.zip" "*.psd" "*.iso"
   git add .gitattributes
   git lfs migrate import --include="*.zip,*.psd"
   ```

3. **Clean up old refs:**
   ```bash
   # Remove all old backups from filter-branch
   git reflog expire --expire=now --all
   git gc --prune=now --aggressive
   ```

4. **Force push (after backup):**
   ```bash
   git push origin --force --all
   git push origin --force --tags
   ```

**Prevention:**
- Set LFS quota in GitHub settings
- Add pre-push hook to check file size:
```bash
#!/bin/bash
MAX_SIZE=50000000  # 50MB
for file in $(git diff --cached --name-only); do
  size=$(git ls-files -s "$file" | awk '{print $4}')
  if [ "$size" -gt "$MAX_SIZE" ]; then
    echo "ERROR: $file exceeds 50MB"
    exit 1
  fi
done
```

---

## 🎯 Quick Reference Commands

### Docker Essential Commands
```bash
# Inspect containers
docker ps -a
docker logs <container>
docker exec -it <container> /bin/sh

# Resource management
docker stats --no-stream
docker system df

# Cleanup
docker system prune -a
docker image prune -a
```

### Kubernetes Essential Commands
```bash
# Debug pods
kubectl get pods -n <namespace>
kubectl describe pod <pod> -n <namespace>
kubectl logs <pod> -n <namespace> --previous

# Node management
kubectl drain <node> --ignore-daemonsets
kubectl uncordon <node>
kubectl cordon <node>
```

### Linux Essential Commands
```bash
# Resource monitoring
htop
iotop
netstat -tlnp
df -h
free -h

# Process management
ps aux | sort -nk3
top
kill -15 <pid>
```

### Azure Essential Commands
```bash
# VM management
az vm show -g <rg> -n <vm>
az vm restart -g <rg> -n <vm>

# Monitor
az monitor metrics list --resource <resource-id>
```

### Git Essential Commands
```bash
# Undo changes
git reset --hard HEAD~1
git revert <commit>
git stash

# Branching
git branch -a
git checkout -b <branch>
git merge <branch>
```

---

## 📚 Recommended Study Resources

1. **Docker:** Official documentation, Play with Docker
2. **Kubernetes:** kubectl reference, Kubernetes the hard way
3. **Linux:** `man` pages, `tldr` command
4. **Azure:** Microsoft Learn, Azure Friday podcast
5. **Git:** Pro Git book, Git Flight Rules

---

*Document prepared for DevOps Engineering interviews*
*Last Updated: 2024*
*Total Questions: 100*