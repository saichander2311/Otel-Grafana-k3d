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

<img width="940" height="444" alt="image" src="https://github.com/user-attachments/assets/398b8eec-cf8d-4acf-a81f-17d38b1e0a9d" />


2. Add the required configuration and application files to the repository:
   - `Otel-values.yaml` — Helm values for the OpenTelemetry Collector
   - `tempo-values.yaml` — Helm values for Grafana Tempo
   - `grafana-values.yaml` — Helm values for Grafana (preconfigured with the Tempo data source)
   - `api_error_stream.py` — Python application simulating API requests and errors with OpenTelemetry tracing
   - `README.md` — Project overview

<img width="940" height="440" alt="image" src="https://github.com/user-attachments/assets/b46865a3-09a4-48a5-bb00-a2073a7a95c2" />

---

## Step 2: Launch a GitHub Codespace

1. From the `saichander2311/Otel-Grafana-k3d` repository, create a new Codespace on the `main` branch using a **4-core** machine type.

<img width="940" height="360" alt="image" src="https://github.com/user-attachments/assets/cea84f8e-7cc7-4f78-aa4d-1ae8e3d9e69d" />


2. Once the Codespace initializes, open the integrated terminal and review `grafana-values.yaml` to verify that Tempo (`http://tempo.monitoring.svc.cluster.local:3200`) is configured as the default data source.

<img width="940" height="425" alt="image" src="https://github.com/user-attachments/assets/586771b6-5dd3-4118-9da6-e238469bb73e" />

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

<img width="940" height="498" alt="image" src="https://github.com/user-attachments/assets/4b958f0c-642d-452e-b337-db3ea8b0dea5" />

3. Verify the cluster node is `Ready` and create the `monitoring` namespace:

   ```bash
   kubectl get nodes -o wide
   kubectl create namespace monitoring
   kubectl get ns
   ```

<img width="940" height="226" alt="image" src="https://github.com/user-attachments/assets/dbac9472-53c8-4cf9-946b-1fb71d8da1a5" />

---

## Step 4: Add and Update Helm Repositories

1. Add the **Grafana**, **OpenTelemetry**, and **Prometheus Community** Helm chart repositories, then update the local cache:

   ```bash
   helm repo add grafana https://grafana.github.io/helm-charts
   helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
   helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
   helm repo update
   ```

<img width="940" height="286" alt="image" src="https://github.com/user-attachments/assets/110b1aae-fc2f-41a3-8cb8-988876eab3ca" />

2. Confirm that all three repositories appear in your Helm repository list:

   ```bash
   helm repo list
   ```

<img width="940" height="134" alt="image" src="https://github.com/user-attachments/assets/82246b93-0479-45ad-b0ac-b7898fde2ed2" />

---

## Step 5: Install Prometheus Operator CRDs

Because `serviceMonitor.enabled: true` is used in the observability stack configuration, install the Prometheus Operator Custom Resource Definitions (CRDs) if they are not already present:

```bash
kubectl get crd servicemonitors.monitoring.coreos.com

helm upgrade --install prometheus-operator-crds \
  prometheus-community/prometheus-operator-crds \
  --namespace monitoring
```

<img width="940" height="244" alt="image" src="https://github.com/user-attachments/assets/a216647e-56aa-4672-904d-9e2c8cc293d7" />

---

## Step 6: Deploy Grafana Tempo

1. Install **Tempo** into the `monitoring` namespace using `tempo-values.yaml`:

   ```bash
   helm upgrade --install tempo grafana/tempo \
     --namespace monitoring \
     --values tempo-values.yaml
   ```

<img width="940" height="285" alt="image" src="https://github.com/user-attachments/assets/77308762-087f-427c-8935-dbe43b5952e0" />

2. Verify that the `tempo-0` pod (`2/2 Running`) and the `tempo` ClusterIP service (ports `3200`, `4317`, `4318`, etc.) are active:

   ```bash
   kubectl get pods -n monitoring
   kubectl get svc -n monitoring
   ```

<img width="940" height="128" alt="image" src="https://github.com/user-attachments/assets/201d73b6-be57-4308-aa9c-496d938c904f" />

---

## Step 7: Deploy the OpenTelemetry Collector

1. Install the **OpenTelemetry Collector** into the `monitoring` namespace using `Otel-values.yaml`:

   ```bash
   helm upgrade --install otel open-telemetry/opentelemetry-collector \
     --namespace monitoring \
     --values Otel-values.yaml
   ```

<img width="940" height="195" alt="image" src="https://github.com/user-attachments/assets/c036bc78-23c1-417f-b164-da3ae0815228" />

2. Confirm that the `otel-opentelemetry-collector` pod (`1/1 Running`) and service (exposing OTLP ports `4317` and `4318`) are running:

   ```bash
   kubectl get pods -n monitoring
   kubectl get svc -n monitoring
   ```

<img width="940" height="181" alt="image" src="https://github.com/user-attachments/assets/2612f844-62e4-4c6f-83c3-c3d95add3771" />

---

## Step 8: Deploy Grafana

1. Install **Grafana** into the `monitoring` namespace using `grafana-values.yaml`:

   ```bash
   helm upgrade --install grafana grafana/grafana \
     --namespace monitoring \
     --values grafana-values.yaml
   ```

<img width="940" height="463" alt="image" src="https://github.com/user-attachments/assets/a2635e07-4615-48be-8c01-ba58546c9445" />

2. Verify that all three components (`grafana`, `otel-opentelemetry-collector`, and `tempo-0`) are running in the `monitoring` namespace:

   ```bash
   kubectl get pods -n monitoring
   kubectl get svc -n monitoring
   ```

<img width="940" height="225" alt="image" src="https://github.com/user-attachments/assets/1ce22505-6803-4f78-8fe8-e483ebba99a2" />

3. Forward local port `3000` to the Grafana service (`port 80`):

   ```bash
   kubectl port-forward -n monitoring svc/grafana 3000:80
   ```

<img width="940" height="144" alt="image" src="https://github.com/user-attachments/assets/9f1c6714-b68c-4f30-b782-57d8d1549b07" />

---

## Step 9: Run the Python Application and Forward the OTel Collector Port

1. Run the trace-generating Python script:

   ```bash
   python3 api_error_stream.py
   ```

   > **Troubleshooting (`Connection refused`):** If the script outputs `"export_error": "<urlopen error [Errno 111] Connection refused>"` and `"exported": false`, the application cannot yet reach the collector's OTLP HTTP port (`4318`) on `localhost`.

<img width="940" height="219" alt="image" src="https://github.com/user-attachments/assets/a408c8ee-38e9-48f0-9154-f434de65ce9b" />

2. In a separate terminal, forward local port `4318` to the `otel-opentelemetry-collector` service:

   ```bash
   kubectl port-forward -n monitoring svc/otel-opentelemetry-collector 4318:4318
   ```

<img width="940" height="176" alt="image" src="https://github.com/user-attachments/assets/1b0b2d1c-eb6e-4aeb-9012-c7850fe1632a" />

3. Re-run `python3 api_error_stream.py`. Each simulated request (`/api/health`, `/api/payments`, including `502` error responses) will now generate a `trace_id` and show `"exported": true`:

   ```bash
   python3 api_error_stream.py
   ```

<img width="940" height="189" alt="image" src="https://github.com/user-attachments/assets/b0c5ffa1-47cc-40f2-b7f5-99709ebf0104" />

---

## Step 10: Query Traces in Grafana Using TraceQL

1. Open Grafana in your browser (via the forwarded port `3000`) and log in using the credentials defined in `grafana-values.yaml` (`admin` / `admin123`).

<img width="940" height="453" alt="image" src="https://github.com/user-attachments/assets/45799fb2-32ed-4aa2-bb24-bdcc54acc326" />

2. Navigate to **Connections → Data sources** and confirm that **Tempo** (`http://tempo.monitoring.svc.cluster.local:3200`) is listed as the `default` data source.

<img width="940" height="327" alt="image" src="https://github.com/user-attachments/assets/36989585-4783-4e61-bb10-fca769da819f" />

3. Go to **Explore**, select **Tempo**, switch the query type to **TraceQL**, and run the following query to inspect traces from the Python service:

   ```traceql
   { resource.service.name = "api-gateway-sim" }
   ```

<img width="940" height="451" alt="image" src="https://github.com/user-attachments/assets/0e671c3d-cfd8-4e60-a9f2-a4fd89b7fc12" />

---

