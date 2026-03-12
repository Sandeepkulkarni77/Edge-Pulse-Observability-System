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

