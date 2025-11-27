# NovaMart CI Lab Q2

Simple Flask app and Jenkins pipeline for Docker-based CI.

- Flask app: `app.py`
- Docker image: `novamartsvc:1`
- Container port: `5000` mapped to host port `12216`
- Jenkins pipeline stages:
  - Pre-check Docker (fails build if Docker is missing)
  - Checkout
  - Build Docker image
  - Run container
