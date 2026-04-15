# Kubernetes Monitoring using Prometheus and Grafana

## Project Overview

This project demonstrates how to monitor a Kubernetes cluster using Prometheus and Grafana.

Prometheus is used to collect system metrics such as CPU usage, memory usage, and pod status from the Kubernetes cluster. Grafana is used to visualize these metrics through interactive dashboards.

The monitoring system helps administrators understand the performance of the cluster and detect potential issues in real time.

---

## Tools Used

- Kubernetes
- Minikube
- Prometheus
- Grafana
- Helm
- GitHub

---

## System Architecture

Kubernetes Cluster  
        ↓  
Node Exporter / Metrics Server  
        ↓  
Prometheus (Collects Metrics)  
        ↓  
Grafana (Visualizes Metrics)

---

## Metrics Monitored

The monitoring system tracks the following metrics:

- CPU Usage
- Memory Usage
- Pod Health
- Node Metrics
- Kubernetes Resource Usage

---

## Grafana Dashboard Panels

The Grafana dashboard includes:

- Global CPU Usage
- Global RAM Usage
- Cluster CPU Utilization
- Cluster Memory Utilization
- Running Pods
- Kubernetes Resource Count

---

## Project Output

The monitoring system successfully visualizes:

- CPU usage of the Kubernetes cluster
- Memory usage of the cluster
- Pod health and resource metrics

---

## Conclusion

This project successfully implements Kubernetes monitoring using Prometheus and Grafana. Prometheus collects system metrics while Grafana provides graphical dashboards for visualization. This setup helps administrators monitor cluster performance efficiently.

---

## Future Enhancements

- Add Alertmanager for real-time alerts
- Monitor application-level metrics
- Integrate with cloud monitoring tools
- Implement automated scaling based on metrics