# Deploying OpenTelemetry, Tempo, and Grafana with k3d on GitHub Codespaces

This guide walks through setting up an observability stack—**OpenTelemetry Collector**, **Grafana Tempo**, and **Grafana**—on a local **k3d** Kubernetes cluster inside **GitHub Codespaces**, and verifying end-to-end distributed tracing using a simulated Python API (`api_error_stream.py`).

---

## Architecture Overview

1. **Python Application (`api_error_stream.py`)**: Simulates API traffic (`/api/health`, `/api/payments`, `/api/orders`) and exports OTLP HTTP traces to `localhost:4318`.
2. **OpenTelemetry Collector (`otel`)**: Receives traces over OTLP (gRPC/HTTP) and forwards them to Tempo.
3. **Grafana Tempo (`tempo`)**: Stores and indexes distributed traces.
4. **Grafana (`grafana`)**: Queries Tempo via TraceQL and visualizes trace data.

---

## Step 1: Create a GitHub Repository and Add Configuration Files

1. Create a new public repository on GitHub named **`Otel-Grafana-k3d`**.

   ![Create a new repository](images/01-create-repo.png)

2. Add the required configuration and application files to the repository:
   - `Otel-values.yaml` — Helm values for the OpenTelemetry Collector
   - `tempo-values.yaml` — Helm values for Grafana Tempo
   - `grafana-values.yaml` — Helm values for Grafana (preconfigured with the Tempo data source)
   - `api_error_stream.py` — Python application simulating API requests and errors with OpenTelemetry tracing
   - `README.md` — Project overview

   ![Repository files](images/02-repo-files.png)

---

## Step 2: Launch a GitHub Codespace

1. From the `saichander2311/Otel-Grafana-k3d` repository, create a new Codespace on the `main` branch using a **4-core** machine type.

   ![Create codespace](images/03-create-codespace.png)

2. Once the Codespace initializes, open the integrated terminal and review `grafana-values.yaml` to verify that Tempo (`http://tempo.monitoring.svc.cluster.local:3200`) is configured as the default data source.

   ![Codespace workspace](images/04-codespace-workspace.png)

---

## Step 3: Install k3d and Create a Kubernetes Cluster

1. Install **k3d** using the official installation script:

   ```bash
   curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
   ```

2. Create a single-node k3d cluster named `ai-devops-lab` with Traefik disabled:

   ```bash
   k3d cluster create ai-devops-lab \
     --servers 1 \
     --agents 0 \
     --k3s-arg "--disable=traefik@server:0"
   ```

   ![Install k3d and create cluster](images/05-install-k3d-cluster.png)

3. Verify the cluster node is `Ready` and create the `monitoring` namespace:

   ```bash
   kubectl get nodes -o wide
   kubectl create namespace monitoring
   kubectl get ns
   ```

   ![Check nodes and create namespace](images/06-nodes-and-namespace.png)

---

## Step 4: Add and Update Helm Repositories

1. Add the **Grafana**, **OpenTelemetry**, and **Prometheus Community** Helm chart repositories, then update the local cache:

   ```bash
   helm repo add grafana https://grafana.github.io/helm-charts
   helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
   helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
   helm repo update
   ```

   ![Add and update Helm repos](images/07-helm-repo-add.png)

2. Confirm that all three repositories appear in your Helm repository list:

   ```bash
   helm repo list
   ```

   ![Helm repo list](images/08-helm-repo-list.png)

---

## Step 5: Install Prometheus Operator CRDs

Because `serviceMonitor.enabled: true` is used in the observability stack configuration, install the Prometheus Operator Custom Resource Definitions (CRDs) if they are not already present:

```bash
kubectl get crd servicemonitors.monitoring.coreos.com

helm upgrade --install prometheus-operator-crds \
  prometheus-community/prometheus-operator-crds \
  --namespace monitoring
```

![Install Prometheus Operator CRDs](images/09-install-crds.png)

---

## Step 6: Deploy Grafana Tempo

1. Install **Tempo** into the `monitoring` namespace using `tempo-values.yaml`:

   ```bash
   helm upgrade --install tempo grafana/tempo \
     --namespace monitoring \
     --values tempo-values.yaml
   ```

   ![Deploy Tempo](images/10-deploy-tempo.png)

2. Verify that the `tempo-0` pod (`2/2 Running`) and the `tempo` ClusterIP service (ports `3200`, `4317`, `4318`, etc.) are active:

   ```bash
   kubectl get pods -n monitoring
   kubectl get svc -n monitoring
   ```

   ![Verify Tempo pod and service](images/11-verify-tempo.png)

---

## Step 7: Deploy the OpenTelemetry Collector

1. Install the **OpenTelemetry Collector** into the `monitoring` namespace using `Otel-values.yaml`:

   ```bash
   helm upgrade --install otel open-telemetry/opentelemetry-collector \
     --namespace monitoring \
     --values Otel-values.yaml
   ```

   ![Deploy OpenTelemetry Collector](images/12-deploy-otel.png)

2. Confirm that the `otel-opentelemetry-collector` pod (`1/1 Running`) and service (exposing OTLP ports `4317` and `4318`) are running:

   ```bash
   kubectl get pods -n monitoring
   kubectl get svc -n monitoring
   ```

   ![Verify OpenTelemetry pod and service](images/13-verify-otel.png)

---

## Step 8: Deploy Grafana

1. Install **Grafana** into the `monitoring` namespace using `grafana-values.yaml`:

   ```bash
   helm upgrade --install grafana grafana/grafana \
     --namespace monitoring \
     --values grafana-values.yaml
   ```

   ![Deploy Grafana](images/14-deploy-grafana.png)

2. Verify that all three components (`grafana`, `otel-opentelemetry-collector`, and `tempo-0`) are running in the `monitoring` namespace:

   ```bash
   kubectl get pods -n monitoring
   kubectl get svc -n monitoring
   ```

   ![Verify Grafana pod and service](images/15-verify-grafana.png)

3. Forward local port `3000` to the Grafana service (`port 80`):

   ```bash
   kubectl port-forward -n monitoring svc/grafana 3000:80
   ```

   ![Port forward Grafana](images/16-port-forward-grafana.png)

---

## Step 9: Run the Python Application and Forward the OTel Collector Port

1. Run the trace-generating Python script:

   ```bash
   python3 api_error_stream.py
   ```

   > **Troubleshooting (`Connection refused`):** If the script outputs `"export_error": "<urlopen error [Errno 111] Connection refused>"` and `"exported": false`, the application cannot yet reach the collector's OTLP HTTP port (`4318`) on `localhost`.

   ![Initial run showing connection refused](images/17-python-connection-refused.png)

2. In a separate terminal, forward local port `4318` to the `otel-opentelemetry-collector` service:

   ```bash
   kubectl port-forward -n monitoring svc/otel-opentelemetry-collector 4318:4318
   ```

   ![Port forward OTel Collector 4318](images/18-port-forward-otel.png)

3. Re-run `python3 api_error_stream.py`. Each simulated request (`/api/health`, `/api/payments`, including `502` error responses) will now generate a `trace_id` and show `"exported": true`:

   ```bash
   python3 api_error_stream.py
   ```

   ![Successful trace export](images/19-python-exported-true.png)

---

## Step 10: Query Traces in Grafana Using TraceQL

1. Open Grafana in your browser (via the forwarded port `3000`) and log in using the credentials defined in `grafana-values.yaml` (`admin` / `admin123`).

   ![Grafana welcome screen](images/20-grafana-home.png)

2. Navigate to **Connections → Data sources** and confirm that **Tempo** (`http://tempo.monitoring.svc.cluster.local:3200`) is listed as the `default` data source.

   ![Grafana data sources](images/21-grafana-datasources.png)

3. Go to **Explore**, select **Tempo**, switch the query type to **TraceQL**, and run the following query to inspect traces from the Python service:

   ```traceql
   { resource.service.name = "api-gateway-sim" }
   ```

   ![Explore traces in Grafana with TraceQL](images/22-grafana-traceql.png)

---

## Screenshot Placement Reference

Save your 22 screenshots inside an `images/` folder next to this Markdown file using the filenames below so all image links render automatically:

| Step | Filename | Description |
| :--- | :--- | :--- |
| 1.1 | `images/01-create-repo.png` | GitHub new repository creation (`Otel-Grafana-k3d`) |
| 1.2 | `images/02-repo-files.png` | Repository file structure with YAML configs and Python script |
| 2.1 | `images/03-create-codespace.png` | GitHub Codespace creation screen (4-core machine) |
| 2.2 | `images/04-codespace-workspace.png` | VS Code Codespace showing `grafana-values.yaml` and terminal |
| 3.1 | `images/05-install-k3d-cluster.png` | Installing `k3d` and creating `ai-devops-lab` cluster |
| 3.3 | `images/06-nodes-and-namespace.png` | Checking cluster nodes and creating `monitoring` namespace |
| 4.1 | `images/07-helm-repo-add.png` | Adding Grafana, OpenTelemetry, and Prometheus Helm repos |
| 4.2 | `images/08-helm-repo-list.png` | Listing configured Helm repositories |
| 5 | `images/09-install-crds.png` | Checking and installing `prometheus-operator-crds` |
| 6.1 | `images/10-deploy-tempo.png` | Installing Tempo via Helm |
| 6.2 | `images/11-verify-tempo.png` | Checking Tempo pod and service status |
| 7.1 | `images/12-deploy-otel.png` | Installing OpenTelemetry Collector via Helm |
| 7.2 | `images/13-verify-otel.png` | Checking OpenTelemetry Collector pod and service status |
| 8.1 | `images/14-deploy-grafana.png` | Installing Grafana via Helm |
| 8.2 | `images/15-verify-grafana.png` | Checking all pods and services in `monitoring` |
| 8.3 | `images/16-port-forward-grafana.png` | Port-forwarding Grafana service (`3000:80`) |
| 9.1 | `images/17-python-connection-refused.png` | Running `api_error_stream.py` before port-forwarding `4318` |
| 9.2 | `images/18-port-forward-otel.png` | Port-forwarding OpenTelemetry Collector (`4318:4318`) |
| 9.3 | `images/19-python-exported-true.png` | Re-running `api_error_stream.py` with `"exported": true` |
| 10.1 | `images/20-grafana-home.png` | Grafana home screen after login |
| 10.2 | `images/21-grafana-datasources.png` | Grafana data sources showing Tempo as default |
| 10.3 | `images/22-grafana-traceql.png` | Querying `api-gateway-sim` traces in Grafana Explore with TraceQL |
