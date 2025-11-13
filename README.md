# EKS Observability Lab

This repository contains Kubernetes manifests and Helm values used to deploy a complete **observability stack** on an Amazon EKS cluster.  
It integrates **Prometheus, Grafana, Alertmanager, Elasticsearch, Kibana, and Fluent Bit** to provide a full monitoring and logging pipeline.

---

## 🧩 Overview

**Components:**
| Component | Purpose |
|------------|----------|
| `kps-values.yaml` | Helm values for the `kube-prometheus-stack` chart (Prometheus, Grafana, Alertmanager) |
| `es-values.yaml` | Custom single-node Elasticsearch configuration |
| `kibana-values.yaml` | Kibana configuration for visualization |
| `fluent-bit-values.yaml` | Fluent Bit configuration for log forwarding to Elasticsearch |
| `gp3-storageclass.yaml` | AWS EBS gp3 storage class definition |
| `probe-external-http.yaml` | Blackbox exporter probe configuration to monitor external endpoints |

---

## 🧱 Architecture

```text
               +-------------------+
               |    Applications   |
               +---------+---------+
                         |
                         v
       +--------------------------------------+
       |          Fluent Bit DaemonSet        |
       |  Collects logs and forwards to ES    |
       +----------------+---------------------+
                        |
                        v
               +-------------------+
               |  Elasticsearch    |
               |  Kibana           |
               +-------------------+
                        ↑
                        |
       +----------------+---------------------+
       |  Prometheus + Alertmanager + Grafana |
       |  (kube-prometheus-stack)             |
       +--------------------------------------+
```

---

## ⚙️ How to Deploy

### 1. Clone the repository
```bash
git clone https://github.com/<YOUR_GITHUB_USERNAME>/eks-observability-lab.git
cd eks-observability-lab
```

### 2. Install Helm charts

#### a. kube-prometheus-stack
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install kps prometheus-community/kube-prometheus-stack -f kps-values.yaml -n observability --create-namespace
```

#### b. Elasticsearch + Kibana
```bash
helm repo add elastic https://helm.elastic.co
helm install elasticsearch elastic/elasticsearch -f es-values.yaml -n observability
helm install kibana elastic/kibana -f kibana-values.yaml -n observability
```

#### c. Fluent Bit
```bash
helm repo add fluent https://fluent.github.io/helm-charts
helm install fluent-bit fluent/fluent-bit -f fluent-bit-values.yaml -n observability
```

#### d. Apply supporting manifests
```bash
kubectl apply -f gp3-storageclass.yaml
kubectl apply -f probe-external-http.yaml
```

---

## 🔒 Configuration Notes

All sensitive or environment-specific values (e.g., domain names, AWS account IDs, regions) have been replaced with placeholders:
```
<YOUR_DOMAIN>
<YOUR_SUBDOMAIN>
<AWS_REGION>
<VPC_ID>
<SUBNET_ID>
```
Replace these values before deploying to your own environment.

---

## 📈 Result

Once deployed, you can:
- Access **Grafana** at: `https://<GRAFANA_DOMAIN>`
- Access **Kibana** at: `https://<LOGS_DOMAIN>`
- Monitor cluster metrics and logs centrally.

---

## 🧑‍💻 Author

Created by **Rocky Zhang**  
For DevOps learning and practice — AWS EKS Observability Stack  
*(Personal identifiers have been sanitized for public release)*

---

## 📝 License

This project is open-sourced for educational purposes under the MIT License.
