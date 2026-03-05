# Kubernetes Deployment Steps

## Step 1: Build the Java Application
```bash
cd /home/sigmoid/Desktop/k8s/k8s_project_new
mvn clean package
```
This creates a WAR file at `target/docker-java-sample-webapp-1.0-SNAPSHOT.war`

---

## Step 2: Build the Docker Image
```bash
docker build -t java-servlet-app:1.0 .
```

---

## Step 3: Install and Start Minikube (if not already installed)

### Install Minikube:
```bash
# For Linux
curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

### Start Minikube:
```bash
minikube start
```

---

## Step 4: Configure Docker to Use Minikube's Docker Daemon
```bash
eval $(minikube docker-env)
```

### Then rebuild the image (so it's available inside Minikube):
```bash
docker build -t java-servlet-app:1.0 .
```

---

## Step 5: Deploy to Kubernetes

### Apply the Deployment:
```bash
kubectl apply -f k8s-deployment.yaml
```

### Apply the Service:
```bash
kubectl apply -f k8s-service.yaml
```

---

## Step 6: Verify Deployment

### Check Pods:
```bash
kubectl get pods
```

### Check Services:
```bash
kubectl get svc
```

### Check Deployment:
```bash
kubectl get deployment
```

---

## Step 7: Access Your Application

### Get the Minikube IP:
```bash
minikube ip
```

### Access the app in browser:
```
http://<minikube-ip>:30080/?name=YourName
```

Or use curl:
```bash
curl "http://$(minikube ip):30080/?name=YourName"
```

---

## Step 8: View Logs (if needed)

```bash
# Get pod name
kubectl get pods

# View logs
kubectl logs <pod-name>
```

---

## Step 9: Clean Up (when done)

```bash
# Delete service
kubectl delete service java-servlet-service

# Delete deployment
kubectl delete deployment java-servlet-app

# Stop Minikube
minikube stop

# Delete Minikube cluster (optional)
minikube delete
```

---

## Troubleshooting

### If pods are in CrashLoopBackOff:
```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```

### If Docker image is not found:
Make sure you're using Minikube's Docker daemon:
```bash
eval $(minikube docker-env)
docker build -t java-servlet-app:1.0 .
```

### Check Minikube status:
```bash
minikube status
```
