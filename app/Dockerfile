FROM python:3.10

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY sensor_service.py .

CMD ["python", "sensor_service.py"]
