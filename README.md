# DevOps Observability Assignment

## Step 1: Containerized the Sensor Service

The provided Python sensor service was containerized using Docker.

### Build the Image

docker build -t sensor-service .

### Run the Container

docker run -p 8000:8000 sensor-service

### Application Endpoints

/sensor → returns simulated sensor response
/metrics → exposes Prometheus metrics

### Verification

The application was successfully verified in the browser.
The `/metrics` endpoint exposes Prometheus metrics such as:

* sensor_requests_total
* sensor_cpu_spike
* sensor_processing_latency_seconds

These metrics will later be scraped by Prometheus for monitoring.

Screenshots included for:
* Docker image build
<img width="1394" height="435" alt="Screenshot 2026-03-12 232908" src="https://github.com/user-attachments/assets/f6c6cbdf-f9ad-4798-9e25-c9e2c2371cfd" />

* Running container
<img width="1475" height="214" alt="Screenshot 2026-03-12 232653" src="https://github.com/user-attachments/assets/862f3110-505c-4dab-bdb3-6ab388fa8b2a" />

* `/sensor` endpoint
<img width="1918" height="706" alt="Screenshot 2026-03-12 233253" src="https://github.com/user-attachments/assets/03fb57f4-494f-4ebf-85c7-9565c1a722c3" />

* `/metrics` endpoint
<img width="1910" height="736" alt="Screenshot 2026-03-12 233322" src="https://github.com/user-attachments/assets/c21a392c-7760-45a7-b928-e425059ddf04" />

## Step 2: Deploying the Observability Stack

The monitoring stack was deployed using Docker Compose with three services:

- **sensor-service** – Python application exposing metrics
- **prometheus** – collects metrics from the service
- **grafana** – visualizes the collected metrics

The stack is started using:

docker compose up --build -d

<img width="1847" height="267" alt="Screenshot 2026-03-13 192023" src="https://github.com/user-attachments/assets/6722d9d1-0883-4b10-b282-633c117b3d27" />

## Step 3: Prometheus Metrics Scraping

Prometheus was configured to scrape metrics from the sensor service using the `/metrics` endpoint.

The service is successfully scraped and appears **UP** in the Prometheus Targets page.

<img width="1917" height="546" alt="Screenshot 2026-03-13 191345" src="https://github.com/user-attachments/assets/e6b6fdbf-ef70-4b98-a0e8-646c60213ea6" />

## Step 4: Metrics Endpoint Verification

The sensor service exposes metrics through the `/metrics` endpoint which can be accessed directly.

curl http://localhost:8000/metrics

<img width="1702" height="710" alt="Screenshot 2026-03-13 191922" src="https://github.com/user-attachments/assets/d5e8456c-5e0e-4e32-9ef9-27821dde46b4" />

<img width="1715" height="669" alt="Screenshot 2026-03-13 191941" src="https://github.com/user-attachments/assets/99a31f9d-d867-4a30-ab54-be98c5823f84" />

## Step 5: Grafana Visualization

Grafana was integrated with Prometheus to visualize the metrics collected from the sensor service.

Prometheus was added as a data source in Grafana using, a sample query was executed to visualize metrics:sensor_requests_total

<img width="1296" height="782" alt="Screenshot 2026-03-13 192723" src="https://github.com/user-attachments/assets/f7fee8a1-776d-4c16-89fd-dbeef2b58fef" />


**Why Prometheus?**

As mentioned in the assignment requirements, a justification for the monitoring tool choice was needed. I chose **Prometheus** because it is a widely adopted monitoring system in cloud-native environments. It integrates well with containerized services and provides built-in optimizations such as configurable scrape intervals, short retention periods, and WAL compression to help reduce memory usage.

**Why Grafana?**

I chose **Grafana** as the visualization layer because it integrates seamlessly with Prometheus and provides an efficient way to visualize metrics through dashboards. It allows easy monitoring of CPU usage, memory usage, and scrape metrics while keeping the visualization layer lightweight.


## Step 6: Resource Optimization

To meet the device constraints (≤300 MB total memory), memory limits were applied to each service in the Docker Compose configuration.

Example limits applied:

- sensor-service → 80 MB
- prometheus → 100 MB
- grafana → 120 MB

This ensures the observability stack remains lightweight and suitable for resource-constrained environments.

### Memory Limits Configuration

To keep the observability stack lightweight, memory limits were configured for each service.
services:

```yaml

 sensor-service:
    mem_limit: 80m
    memswap_limit: 80m

  prometheus:
    mem_limit: 100m
    memswap_limit: 100m

  grafana:
    mem_limit: 120m
    memswap_limit: 120m

```

## Step 7: Performance Budget Report

### Memory Usage (Before vs After)

Before optimization, the application contained inefficient logic that caused unnecessary CPU and memory usage. Large memory allocations and artificial CPU loops were present in the Python service, which could lead to higher resource consumption.

After optimization, these inefficiencies were removed and container memory limits were applied in the Docker Compose configuration:

- sensor-service → 80 MB  
- prometheus → 100 MB  
- grafana → 120 MB  

This ensures the entire observability stack runs within the **300 MB memory constraint** required by the assignment.

---

### Identified Bottlenecks in the Python Service

The original Python service contained several inefficiencies:

1. A CPU-intensive loop that consumed processing time without performing useful work.
2. Large temporary memory allocations using a 5 MB data blob.
3. Large response payloads returned from the `/sensor` endpoint.

These issues could cause CPU spikes, memory spikes, and slower response times for Prometheus scraping.

The optimized version removes these inefficiencies to improve performance and stability.

---

### Observability Design Decisions

Prometheus was selected as the metrics collection system because it is widely used in cloud-native environments and integrates easily with containerized applications.

Grafana was used as the visualization layer to provide dashboards for monitoring application metrics such as request counts, latency, and simulated CPU spikes.

This combination allows efficient monitoring while keeping the observability stack lightweight.

---

### Custom Metrics and Reasoning

The Python service exposes the following metrics:

- `sensor_requests_total` – tracks the number of sensor requests
- `sensor_cpu_spike` – simulates CPU spike conditions
- `sensor_processing_latency_seconds` – measures processing latency

These metrics help monitor application behavior and detect performance issues such as increased latency or abnormal CPU activity.

---

### Improvement With One More Week

If given additional time, further improvements could include:

- implementing Prometheus alerting rules for abnormal metrics
- performing load testing to analyze system behavior under higher traffic
- adding more detailed custom metrics for deeper observability
- further optimizing the Python service to simulate realistic edge-device workloads


## Benefits of Resource Optimization

Optimizing the application and applying memory limits provides several advantages:

- **Reduced Resource Usage** – Removing unnecessary CPU loops and large memory allocations ensures the application consumes minimal system resources.
- **Stable Metrics Collection** – A lightweight service responds faster to Prometheus scrape requests, preventing timeouts and scrape failures.
- **Improved System Reliability** – Limiting container memory prevents resource exhaustion and ensures the monitoring stack runs smoothly.
- **Better Suitability for Edge Devices** – Since the assignment simulates a resource-constrained environment, optimizing memory usage ensures the observability stack can run on devices with limited resources.
- **Efficient Monitoring** – Prometheus and Grafana can collect and visualize metrics without affecting the performance of the application.

These optimizations ensure that the monitoring stack remains efficient while still providing full observability of the sensor service.

## Conclusion

In this assignment, a lightweight observability stack was successfully implemented for a Python-based sensor service.

The application was containerized using Docker and deployed alongside Prometheus and Grafana using Docker Compose. Prometheus was configured to scrape metrics from the service, while Grafana was used to visualize these metrics through queries and graphs.

The system was also optimized to operate within resource constraints by reducing unnecessary processing and applying memory limits to each container. This ensures that the monitoring stack remains stable and efficient even in environments with limited system resources.

Overall, the final setup demonstrates how Docker, Prometheus, and Grafana can be combined to build a scalable and efficient monitoring solution for applications running in constrained environments.






