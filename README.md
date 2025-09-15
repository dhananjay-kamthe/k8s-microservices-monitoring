# Kubernetes Microservices Deployment with Monitoring

## 📌 Project Overview
This project demonstrates how to deploy a **microservices-based application** on **Kubernetes clusters** using **Helm charts** and monitor the cluster with **Prometheus + Grafana**.

## ⚙️ Tech Stack
- Kubernetes
- Helm
- Prometheus (kube-prometheus-stack)
- Grafana
- Alertmanager

## Project Structure
```
k8s-microservices-monitoring/
├── README.md
├── helm-charts/
│   ├── microservice1/
│   └── microservice2/
├── monitoring/
│   ├── prometheus/
│   ├── grafana/
│   └── alertmanager/
└── manifests/
    ├── namespace.yaml
    └── ingress-controller.yaml
```

## 🚀 Steps to Deploy

1. Clone the repository
```bash
git clone https://github.com/your-username/k8s-microservices-monitoring.git
cd k8s-microservices-monitoring
```

2. Create namespaces
```bash
kubectl apply -f manifests/namespace.yaml
```

3. Deploy microservices via Helm
```bash
helm install microservice1 ./helm-charts/microservice1 -n dev
helm install microservice2 ./helm-charts/microservice2 -n dev
```

4. Install Prometheus & Grafana (kube-prometheus-stack)
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

helm install prometheus prometheus-community/kube-prometheus-stack -f monitoring/prometheus/values.yaml -n monitoring
helm install grafana grafana/grafana -f monitoring/grafana/values.yaml -n monitoring
```

5. Access Grafana
```bash
kubectl get svc -n monitoring
# Retrieve grafana admin password:
kubectl get secret grafana -n monitoring -o jsonpath="{.data.admin-password}" | base64 --decode
```

## 📊 Monitoring Features
- CPU, Memory, and Pod metrics collected by Prometheus
- Dashboards in Grafana (sample included)
- Alertmanager config for email/pagerduty alerts (example)

## 🔧 Notes
- Replace image repositories and tags in `helm-charts/*/values.yaml` with your actual images.
- For production, secure Grafana with ingress + TLS and enable persistent storage for Prometheus/Grafana.

## 📌 Future Enhancements
- CI/CD integration (GitHub Actions/Jenkins)
- Centralized logging with EFK stack
- Service mesh (Istio/Linkerd)

