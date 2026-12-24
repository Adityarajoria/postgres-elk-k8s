# postgres-elk-k8s
# PostgreSQL ELK Stack on Kubernetes with Jenkins CI/CD

## 1. Project Overview

This project deploys PostgreSQL 17 on Kubernetes and integrates the ELK Stack (Elasticsearch, Logstash, and Kibana) for centralized PostgreSQL log collection, processing, storage, and visualization.

Jenkins is used to automate the Kubernetes deployment process through a CI/CD pipeline.

### Objectives

- Deploy PostgreSQL 17 on Kubernetes.
- Store PostgreSQL data using Persistent Volumes.
- Collect PostgreSQL logs using Logstash.
- Store and index logs in Elasticsearch.
- Visualize PostgreSQL logs using Kibana.
- Automate deployment using Jenkins CI/CD.
- Manage database credentials securely using Kubernetes Secrets.

## 2. Technologies Used

| Technology | Purpose |
|---|---|
| Ubuntu 24.04 | Host operating system |
| Kubernetes | Container orchestration |
| Minikube | Local Kubernetes cluster |
| PostgreSQL 17 | Relational database |
| Elasticsearch 8.17.0 | Log storage and indexing |
| Logstash 8.17.0 | Log collection and processing |
| Kibana 8.17.0 | Log visualization |
| Jenkins | CI/CD automation |
| Docker | Container runtime |
| YAML | Kubernetes configuration |

## 3. Project Architecture

```text
                 Developer
                     |
                     v
                  GitHub
                     |
                     v
                  Jenkins
                     |
              CI/CD Pipeline
                     |
             Validate YAML Files
                     |
              Manual Approval
                     |
                     v
              Kubernetes Cluster
                     |
       +-------------+-------------+
       |             |             |
       v             v             v
   PostgreSQL   Elasticsearch    Kibana
       |             ^             |
       |             |             |
       v             |             |
    Logstash --------+             |
       |                           |
       +---- Logs indexed ---------+
                                   |
                                   v
                             Kibana Dashboard
```

### Log Flow

1. PostgreSQL generates database logs.
2. Logstash runs as a sidecar container alongside PostgreSQL.
3. Both containers share a volume containing PostgreSQL log files.
4. Logstash reads and processes the logs.
5. Logstash sends logs to Elasticsearch.
6. Kibana connects to Elasticsearch to visualize the logs.

## 4. Project Directory Structure

```text
postgres-elk/
│
├── elasticsearch/
│   ├── configmap.yaml
│   ├── pvc.yaml
│   ├── headless-service.yaml
│   ├── statefulset.yaml
│   └── service.yaml
│
├── postgres/
│   ├── configmap.yaml
│   ├── pvc.yaml
│   ├── statefulset.yaml
│   └── service.yaml
│
├── logstash/
│   └── configmap.yaml
│
├── kibana/
│   ├── deployment.yaml
│   └── service.yaml
│
├── Jenkinsfile
├── .gitignore
└── README.md
```

**Note:** The PostgreSQL Secret manifest is intentionally excluded from GitHub to protect database credentials.

## 5. Kubernetes Cluster Setup

Start the Minikube cluster:

```bash
minikube start --cpus=4 --memory=8192 --nodes=3
```

Verify the cluster:

```bash
kubectl get nodes -o wide
```

Create the project namespace:

```bash
kubectl create namespace postgres-elk
```

If the namespace already exists, this command may report that it already exists.

Configure the Elasticsearch host kernel requirement:

```bash
sudo sysctl -w vm.max_map_count=1048576
```

## 6. Configure PostgreSQL Credentials

PostgreSQL credentials are stored in a Kubernetes Secret.

Create the Secret without storing the password in Git:

```bash
read -s -p "Enter PostgreSQL password: " DB_PASSWORD
echo

kubectl create secret generic postgres-secret \
  -n postgres-elk \
  --from-literal=POSTGRES_USER=admin \
  --from-literal=POSTGRES_PASSWORD="$DB_PASSWORD" \
  --from-literal=POSTGRES_DB=elkdb

unset DB_PASSWORD
```

Verify the Secret:

```bash
kubectl get secret -n postgres-elk
```

Never commit passwords, private keys, or Kubernetes credentials to GitHub.

## 7. Deploy Elasticsearch

Apply Elasticsearch configuration:

```bash
kubectl apply -f elasticsearch/configmap.yaml
kubectl apply -f elasticsearch/pvc.yaml
kubectl apply -f elasticsearch/headless-service.yaml
kubectl apply -f elasticsearch/service.yaml
kubectl apply -f elasticsearch/statefulset.yaml
```

Verify:

```bash
kubectl get pods -n postgres-elk
kubectl get pvc -n postgres-elk
kubectl get svc -n postgres-elk
```

## 8. Deploy Logstash Configuration

Apply the Logstash ConfigMap:

```bash
kubectl apply -f logstash/configmap.yaml
```

Logstash runs as a sidecar container inside the PostgreSQL StatefulSet.

## 9. Deploy PostgreSQL

Apply PostgreSQL configuration:

```bash
kubectl apply -f postgres/configmap.yaml
kubectl apply -f postgres/pvc.yaml
kubectl apply -f postgres/service.yaml
kubectl apply -f postgres/statefulset.yaml
```

Verify PostgreSQL:

```bash
kubectl get pods -n postgres-elk
kubectl get statefulsets -n postgres-elk
kubectl get pvc -n postgres-elk
```

The PostgreSQL pod contains two containers:

- PostgreSQL database container.
- Logstash log collection container.

## 10. Deploy Kibana

Apply Kibana resources:

```bash
kubectl apply -f kibana/deployment.yaml
kubectl apply -f kibana/service.yaml
```

Verify:

```bash
kubectl get pods -n postgres-elk
kubectl get services -n postgres-elk
```

## 11. Access Kibana

Kibana is exposed through a NodePort Service.

Configured NodePort:

```text
30601
```

Get the Minikube IP:

```bash
minikube ip
```

Open the following URL in your browser:

```text
http://MINIKUBE-IP:30601
```

Replace `MINIKUBE-IP` with the IP returned by Minikube.

## 12. Jenkins CI/CD Pipeline

The project includes a Jenkinsfile that defines the deployment pipeline.

### Pipeline Stages

**Stage 1: Checkout**

- Clone the GitHub repository.
- Retrieve the latest project files.

**Stage 2: Validate Kubernetes YAML**

- Find Kubernetes YAML files.
- Validate the manifests using kubectl dry-run commands.

**Stage 3: Approval for Deployment**

- Wait for manual approval before deploying resources.

**Stage 4: Deploy to Kubernetes**

- Deploy Elasticsearch.
- Deploy Logstash configuration.
- Deploy PostgreSQL.
- Deploy Kibana.

**Stage 5: Verify Deployment**

- Check Kubernetes pods.
- Check Services.
- Check StatefulSets.
- Check Deployments.
- Check Persistent Volume Claims.

### Jenkins Configuration

1. Install and configure Jenkins.
2. Configure Git access to the repository.
3. Ensure Jenkins has access to the Kubernetes cluster.
4. Configure the Jenkins job as **Pipeline script from SCM**.
5. Select Git as the source control system.
6. Add the repository URL:

   `https://github.com/Adityarajoria/postgres-elk-k8s`

7. Select the `main` branch.
8. Set the script path to `Jenkinsfile`.
9. Save and run the pipeline.

**Important:** Before running the deployment stage, configure secure Kubernetes Secret creation through Jenkins Credentials. The current Jenkinsfile must also be updated to create the Secret before deploying PostgreSQL.

## 13. Useful Kubernetes Commands

Check all project resources:

```bash
kubectl get all -n postgres-elk
```

Check pods:

```bash
kubectl get pods -n postgres-elk -o wide
```

Check pod logs:

```bash
kubectl logs -n postgres-elk POD_NAME
```

For the PostgreSQL container:

```bash
kubectl logs -n postgres-elk POD_NAME -c postgres
```

For the Logstash container:

```bash
kubectl logs -n postgres-elk POD_NAME -c logstash
```

Check Persistent Volume Claims:

```bash
kubectl get pvc -n postgres-elk
```

Describe a pod:

```bash
kubectl describe pod POD_NAME -n postgres-elk
```

## 14. Security Considerations

- PostgreSQL credentials are stored in Kubernetes Secrets.
- Secret manifests containing actual passwords are excluded from Git.
- `.gitignore` protects the local PostgreSQL Secret file.
- Jenkins should use secure credentials rather than hardcoded passwords.
- Kubernetes access should be granted using appropriate RBAC permissions.
- Never publish kubeconfig files or private SSH keys.

## 15. Future Improvements

- Configure authentication and TLS for Elasticsearch.
- Configure resource limits and requests for all containers.
- Implement monitoring using Prometheus and Grafana.
- Configure automated backups for PostgreSQL.
- Add Jenkins credential management for automated Secret creation.
- Implement automated testing and deployment rollback.
- Configure Kibana dashboards for PostgreSQL performance monitoring.

## 16. GitHub Repository

**Repository:** https://github.com/Adityarajoria/postgres-elk-k8s

---

**Project:** PostgreSQL ELK Stack on Kubernetes with Jenkins CI/CD

**Purpose:** Centralized PostgreSQL log management, visualization, and automated Kubernetes deployment.
