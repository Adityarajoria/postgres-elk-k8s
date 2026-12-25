# E-Commerce Database Monitoring & Analytics Platform

A real-world DevOps project that integrates **PostgreSQL, Logstash, Elasticsearch, Kibana, Kubernetes, and Jenkins** to build an automated database monitoring and analytics platform.

The project collects PostgreSQL logs and e-commerce database records, processes them through Logstash, indexes the data in Elasticsearch, and visualizes insights through Kibana dashboards. The application stack is deployed on Kubernetes, with Jenkins planned for CI/CD automation.

---

## Architecture

```text
              E-Commerce Database
                    |
                    v
               PostgreSQL
              (Kubernetes)
                    |
           +--------+--------+
           |                 |
           v                 v
     PostgreSQL Logs    JDBC Input
           |                 |
           +--------+--------+
                    |
                    v
                 Logstash
              (Data Processing)
                    |
                    v
              Elasticsearch
               (Data Storage)
                    |
                    v
                  Kibana
             (Visualization)
                    |
                    v
          E-Commerce Analytics
                Dashboard


             Jenkins CI/CD
                    |
                    v
          GitHub Repository
                    |
                    v
        YAML Validation & Deployment
                    |
                    v
               Kubernetes
```

## Technologies Used

| Technology           | Purpose                                    |
| -------------------- | ------------------------------------------ |
| Ubuntu 24.04         | Host operating system                      |
| Kubernetes           | Container orchestration                    |
| Minikube             | Local Kubernetes cluster                   |
| PostgreSQL 17        | Relational database                        |
| Logstash 8.17.0      | Data collection and processing             |
| Elasticsearch 8.17.0 | Search and data indexing                   |
| Kibana 8.17.0        | Data visualization                         |
| Docker               | Container image management                 |
| Jenkins              | CI/CD automation                           |
| Git & GitHub         | Version control and source code management |

## Project Features

- PostgreSQL deployed using Kubernetes StatefulSet.
- Persistent storage using Kubernetes PersistentVolumeClaims.
- PostgreSQL database containing e-commerce sample data.
- Logstash collects PostgreSQL logs.
- Logstash JDBC input extracts records from PostgreSQL.
- Custom Logstash Docker image with PostgreSQL JDBC driver.
- Elasticsearch stores processed database records.
- Kibana provides interactive analytics dashboards.
- Kubernetes Services enable communication between components.
- Jenkins integration for YAML validation and deployment automation.
- GitHub repository for project version control.

## E-Commerce Database

The PostgreSQL database is named `elkdb`.

It contains the following tables:

| Table       | Description                    |
| ----------- | ------------------------------ |
| customers   | Customer information           |
| products    | Product details                |
| orders      | Customer orders                |
| order_items | Individual items in orders     |
| payments    | Payment information and status |

Sample data includes 10 customers, 10 products, 10 orders, 19 order items, and 10 payment records.

## Data Pipeline

### 1. PostgreSQL

PostgreSQL stores the e-commerce application data and generates database logs.

### 2. Logstash

Logstash uses two inputs:

- File input: Reads PostgreSQL log files.
- JDBC input: Fetches e-commerce records using SQL queries.

The JDBC pipeline joins `orders`, `customers`, and `payments` tables.

### 3. Elasticsearch

Logstash sends processed data to Elasticsearch.

The main indexes include:

- `ecommerce-orders`
- `postgresql-logs-*`

### 4. Kibana

Kibana uses Elasticsearch indexes to create visualizations and dashboards.

The E-Commerce Analytics Dashboard includes:

- Payment Status Distribution
- Revenue by City
- Orders by Status
- Revenue Over Time
- Revenue by Payment Method

## Kubernetes Deployment

The project uses the `postgres-elk` namespace.

Main Kubernetes resources:

| Component        | Kubernetes Resource         |
| ---------------- | --------------------------- |
| PostgreSQL       | StatefulSet                 |
| Elasticsearch    | StatefulSet                 |
| Logstash         | Container in PostgreSQL Pod |
| Kibana           | Deployment                  |
| PostgreSQL       | Service                     |
| Elasticsearch    | Service                     |
| Kibana           | NodePort Service            |
| Database storage | PVC                         |

### Repository Structure

```text
postgres-elk/
│
├── elasticsearch/
│   ├── configmap.yaml
│   ├── service.yaml
│   └── statefulset.yaml
│
├── kibana/
│   ├── deployment.yaml
│   └── service.yaml
│
├── logstash/
│   ├── configmap.yaml
│   └── Dockerfile
│
├── postgres/
│   ├── configmap.yaml
│   ├── pvc.yaml
│   ├── service.yaml
│   └── statefulset.yaml
│
├── Jenkinsfile
├── .gitignore
└── README.md
```

## Prerequisites

Before deploying the project, make sure you have:

- Ubuntu 24.04 or compatible Linux system
- Docker installed
- Minikube installed
- kubectl installed
- Jenkins installed and running
- Git installed
- Sufficient CPU, RAM, and disk space

## Installation and Setup

### Step 1: Clone Repository

```bash
git clone https://github.com/Adityarajoria/postgres-elk-k8s.git

cd postgres-elk-k8s
```

### Step 2: Start Minikube

```bash
minikube start
```

Verify cluster:

```bash
kubectl get nodes
```

### Step 3: Create Namespace

```bash
kubectl create namespace postgres-elk
```

### Step 4: Create PostgreSQL Secret

Create the database Secret locally. Replace the placeholders with your own credentials.

```bash
kubectl create secret generic postgres-secret \
  --namespace postgres-elk \
  --from-literal=POSTGRES_USER='<your-username>' \
  --from-literal=POSTGRES_PASSWORD='<your-password>' \
  --from-literal=POSTGRES_DB='elkdb'
```

**Security:** Never commit database passwords or `postgres/secret.yaml` to GitHub.

### Step 5: Build Custom Logstash Image

The custom image includes the PostgreSQL JDBC driver.

```bash
eval $(minikube docker-env)

docker build -t postgres-elk-logstash:8.17.0 ./logstash
```

### Step 6: Deploy Elasticsearch

```bash
kubectl apply -f elasticsearch/ -n postgres-elk
```

### Step 7: Deploy Logstash Configuration

```bash
kubectl apply -f logstash/ -n postgres-elk
```

### Step 8: Deploy PostgreSQL

```bash
kubectl apply -f postgres/ -n postgres-elk
```

### Step 9: Deploy Kibana

```bash
kubectl apply -f kibana/ -n postgres-elk
```

### Step 10: Verify Deployment

```bash
kubectl get pods -n postgres-elk

kubectl get services -n postgres-elk

kubectl get statefulsets -n postgres-elk

kubectl get deployments -n postgres-elk

kubectl get pvc -n postgres-elk
```

Wait until the required pods are ready before proceeding.

## Access Kibana

Get the Minikube IP:

```bash
minikube ip
```

Open Kibana in your browser:

```text
http://<MINIKUBE-IP>:30601
```

Create a Kibana Data View:

```text
Index Pattern: ecommerce-orders
Timestamp Field: order_date
```

Open **Analytics → Discover** to inspect indexed records.

## Verify Elasticsearch Data

Check Elasticsearch indexes:

```bash
kubectl exec -n postgres-elk elasticsearch-0 -- \
  curl -s http://localhost:9200/_cat/indices?v
```

Check e-commerce records:

```bash
kubectl exec -n postgres-elk elasticsearch-0 -- \
  curl -s http://localhost:9200/ecommerce-orders/_count?pretty
```

Check Logstash logs:

```bash
kubectl logs -n postgres-elk postgres-0 -c logstash
```

## Jenkins CI/CD

Jenkins is integrated with the GitHub repository to automate the Kubernetes deployment workflow.

Planned pipeline stages:

1. **Checkout:** Clone source code from GitHub.
2. **Validate Kubernetes YAML:** Validate Kubernetes manifests.
3. **Approval for Deployment:** Wait for manual approval.
4. **Deploy to Kubernetes:** Apply Kubernetes manifests.
5. **Verify Deployment:** Check pods, services, StatefulSets, Deployments, and PVCs.

Jenkins requires access to the Kubernetes cluster through a properly configured kubeconfig.


## Learning Outcomes

Through this project, I gained hands-on experience with:

- Deploying stateful applications on Kubernetes.
- Managing persistent storage using PVCs.
- Configuring PostgreSQL and database connectivity.
- Building custom Docker images.
- Integrating Logstash JDBC input with PostgreSQL.
- Indexing and searching data using Elasticsearch.
- Building analytics dashboards in Kibana.
- Managing Kubernetes YAML manifests.
- Integrating GitHub with Jenkins for CI/CD workflows.

## Future Improvements

- Add automated testing to the Jenkins pipeline.
- Improve secret management using Jenkins Credentials or Kubernetes Secrets.
- Configure Elasticsearch security and authentication.
- Add monitoring and alerting.
- Improve pipeline rollback and deployment strategies.

## Author

**Aditya Rajoria**

GitHub: [Adityarajoria](https://github.com/Adityarajoria)

Project Repository: [postgres-elk-k8s](https://github.com/Adityarajoria/postgres-elk-k8s)

---

