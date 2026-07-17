# 🌱 Adaptive Green Datacenter Scheduler

> AI-driven renewable-aware scheduling for distributed datacenters using greedy and NSGA-II-inspired optimization.

This repository implements an intelligent scheduling framework for cloud datacenters that considers solar energy, wind energy, battery availability, and workload demand to reduce reliance on grid electricity and improve renewable utilization. The project is designed for research, simulation, and deployment using Flask, React, Docker, and Kubernetes.

## 📌 Overview

Modern datacenters consume substantial energy and contribute significantly to operational cost and carbon emissions. This project explores a renewable-aware scheduling approach that dynamically allocates workloads across datacenters based on available green energy resources.

The system combines:

- ☀️ Solar energy awareness
- 🌬 Wind energy awareness
- 🔋 Battery availability
- ⚡ Real-time workload demand
- 🧠 Explainable scheduling decisions

Two scheduling strategies are demonstrated:

- Greedy scheduling baseline
- NSGA-II-inspired multi-objective scheduling

## 🚀 Features

- Renewable-aware workload scheduling
- Battery-aware energy harvesting logic
- Multi-objective optimization inspired by NSGA-II
- Flask-based REST API services
- React dashboard for visualization
- LSTM-based renewable energy prediction service
- Dockerized microservices
- Kubernetes deployment manifests
- Explainable AI-style scheduling insights

## 🏗 Architecture

The repository is organized as a set of microservices:

- Energy API: exposes simulated renewable availability by datacenter
- Predictor service: predicts future renewable generation using a trained model
- Scheduler service: assigns workloads to the most suitable node based on energy score
- Dashboard: visualizes node conditions and scheduling decisions
- Kubernetes manifests: deploy the services in a cluster environment

## 🧰 Technologies Used

- Python
- Flask
- React.js
- Docker
- Kubernetes / Minikube
- TensorFlow / Keras
- Joblib
- Recharts
- Bootstrap

## 📂 Project Structure

```text
adaptive-green-datacenter-scheduler
├── dashboard/
│   ├── Dockerfile
│   ├── package.json
│   └── src/
├── data/
│   └── solar_weather.csv
├── energy_api/
│   ├── app.py
│   ├── Dockerfile
│   └── energy_api.py
├── k8s/
│   ├── dashboard-deploy.yaml
│   ├── energy-api-deploy.yaml
│   ├── green-scheduler-deployment.yaml
│   ├── predictor-deploy.yaml
│   ├── rbac.yaml
│   └── sample-pod.yaml
├── predictor/
│   ├── Dockerfile
│   ├── energy_predictor.h5
│   ├── predictor_service.py
│   ├── requirements.txt
│   └── scaler.save
├── scheduler/
│   ├── Dockerfile
│   ├── green_scheduler.py
│   └── requirements.txt
├── train/
│   ├── requirements-train.txt
│   └── train_lstm.py
├── package.json
└── README.md
```

## ⚙ Setup and Run

### 1. Clone the repository

```bash
git clone https://github.com/Abhi-420bytes/adaptive-green-datacenter-scheduler.git
cd adaptive-green-datacenter-scheduler
```

### 2. Backend services

```bash
cd energy_api
pip install -r requirements.txt
python app.py
```

Run the predictor service in another terminal:

```bash
cd predictor
pip install -r requirements.txt
python predictor_service.py
```

### 3. Scheduler service

```bash
cd scheduler
pip install -r requirements.txt
python green_scheduler.py
```

### 4. Dashboard

```bash
cd dashboard
npm install
npm start
```

## 🐳 Docker

Each service has its own Dockerfile and can be built individually.

```bash
docker build -t energy-api ./energy_api
docker build -t predictor ./predictor
docker build -t green-scheduler ./scheduler
docker build -t dashboard ./dashboard
```

## ☸ Kubernetes

The repository includes deployment manifests under the k8s folder.

```bash
kubectl apply -f k8s/
```

## 📊 Research Motivation

This project is intended for academic and applied research into green-aware cloud computing. It demonstrates how renewable energy-aware scheduling can reduce grid consumption, improve sustainability, and offer explainable allocation decisions.

## 👨‍💻 Authors

- Challa Abhiram
- Rao Snehin
- Akhil Kuchibhotla

## 📜 License

This project is intended for academic and research purposes. Feel free to use and extend it with proper attribution.
