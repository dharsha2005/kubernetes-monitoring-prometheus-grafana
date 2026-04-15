# Step 1: Start Kubernetes cluster
minikube start

# Step 2: Check cluster nodes
kubectl get nodes

# Step 3: Enable metrics server
minikube addons enable metrics-server

# Step 4: Verify metrics server
kubectl get pods -n kube-system

# Step 5: Check Helm installation
helm version

# Step 6: Add Prometheus Helm repository
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

# Step 7: Update Helm repository
helm repo update

# Step 8: Install Prometheus + Grafana monitoring stack
helm install monitoring prometheus-community/kube-prometheus-stack

# Step 9: Check monitoring pods
kubectl get pods

# Step 10: Open Grafana dashboard
minikube service monitoring-grafana

# Step 11: (Optional) Create test pod to generate metrics
kubectl run nginx-test --image=nginx

# Step 12: Check running pods
kubectl get pods

# Step 13: Access Prometheus UI
kubectl port-forward svc/monitoring-kube-prometheus-prometheus 9090

# Add Prometheus Data Source in Grafana
# Open Grafana
# Go to Connections → Data Sources
# Click Prometheus
# Enter URL:
#   http://prometheus-monitoring-kube-prometheus-prometheus:9090
# Click Save & Test