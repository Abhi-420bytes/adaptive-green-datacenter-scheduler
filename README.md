# 🌱 Adaptive Green Datacenter Scheduler

> **Adaptive Renewable-Powered Datacenter Scheduling Using NSGA-II and Battery-Aware Energy Harvesting**

An AI-driven cloud scheduling framework that intelligently distributes workloads across geographically distributed datacenters based on renewable energy availability. The system minimizes grid energy consumption, maximizes renewable energy utilization, and provides explainable scheduling decisions using a multi-objective NSGA-II-inspired optimization algorithm.

---

## 📌 Overview

Modern cloud datacenters consume enormous amounts of electricity, leading to high operational costs and increased carbon emissions. This project introduces a renewable-aware scheduling framework that dynamically allocates workloads using:

* ☀️ Solar Energy
* 🌬 Wind Energy
* 🔋 Battery Storage
* ⚡ Real-time Workload Demand

Two scheduling algorithms are implemented and compared:

* Greedy Scheduler (Baseline)
* NSGA-II Inspired Multi-objective Scheduler

The framework demonstrates how intelligent scheduling can significantly reduce dependence on fossil-fuel-based grid energy while maintaining service quality.

---

## 🚀 Features

* Renewable-aware workload scheduling
* Battery-aware energy harvesting
* Multi-objective optimization using NSGA-II principles
* Greedy scheduling baseline
* LSTM-based renewable energy prediction service
* Flask REST APIs
* React dashboard
* Explainable AI-style scheduling insights
* Dockerized microservices
* Kubernetes deployment support
* Performance comparison between scheduling algorithms

---

## 🏗 System Architecture

```
 Renewable Sources
 (Solar | Wind | Battery)
            │
            ▼
    Data Collection Layer
      (Flask REST APIs)
            │
            ▼
      Scheduler Engine
 ┌─────────────────────────┐
 │  Greedy Scheduler       │
 │  NSGA-II Scheduler      │
 └─────────────────────────┘
            │
            ▼
 Workload Allocation Engine
            │
            ▼
 React Dashboard + Explainable AI
```

---

## ⚙ Technologies Used

| Technology            | Purpose                    |
| ---------------------- | --------------------------- |
| Python                 | Backend services            |
| Flask                  | REST APIs                   |
| React.js               | Dashboard                   |
| TensorFlow / Keras     | Renewable energy prediction |
| Docker                 | Containerization             |
| Kubernetes (Minikube)  | Orchestration                |
| NSGA-II                | Multi-objective scheduling  |
| Bootstrap              | UI                           |
| Recharts               | Visualization                |

---

## 📂 Project Structure

```
adaptive-green-datacenter-scheduler
│
├── energy_api/
│   ├── app.py
│   ├── energy_api.py
│   ├── Dockerfile
│   └── requirements.txt
│
├── scheduler/
│   ├── green_scheduler.py
│   ├── Dockerfile
│   └── requirements.txt
│
├── predictor/
│   ├── predictor_service.py
│   ├── Dockerfile
│   └── requirements.txt
│
├── train/
│   ├── train_lstm.py
│   └── requirements-train.txt
│
├── dashboard/
│   ├── src/
│   ├── public/
│   ├── Dockerfile
│   └── package.json
│
├── data/
│   └── solar_weather.csv
│
├── k8s/
│   ├── dashboard-deploy.yaml
│   ├── energy-api-deploy.yaml
│   ├── green-scheduler-deployment.yaml
│   ├── predictor-deploy.yaml
│   ├── rbac.yaml
│   └── sample-pod.yaml
│
└── README.md
```

---

## 🧠 Scheduling Algorithms

### Greedy Scheduler

* Allocates renewable energy immediately.
* Simple and fast.
* Time Complexity: **O(N)**

**Advantages**

* Low computational overhead
* Easy to implement
* Suitable for real-time systems

### NSGA-II Inspired Scheduler

Optimizes multiple objectives simultaneously:

* Maximize renewable energy usage
* Minimize grid energy consumption
* Maximize load satisfaction
* Improve battery utilization

**Advantages**

* Better global optimization
* Balanced resource allocation
* Explainable scheduling decisions
* Higher renewable coverage

---

## 📊 Performance Metrics

The framework evaluates:

* Renewable Energy Utilization
* Grid Energy Consumption
* Renewable Coverage Ratio
* Battery Utilization
* Carbon Emission Reduction
* Workload Satisfaction

---

## 🌍 Explainable AI

Each scheduling decision is accompanied by an explanation such as:

> **Datacenter A** received higher workload because of high solar generation (220W), sufficient battery charge (82%), and low workload demand, resulting in a higher optimization score.

---

## 📈 Dashboard

The dashboard provides:

* Renewable Energy Distribution
* Solar vs Wind Comparison
* Battery Levels
* Workload Allocation
* Greedy vs NSGA-II Comparison
* Explainable AI Insights

---

## 🐳 Running the Project

### Clone Repository

```bash
git clone https://github.com/Abhi-420bytes/adaptive-green-datacenter-scheduler.git
cd adaptive-green-datacenter-scheduler
```

### Energy API

```bash
cd energy_api
pip install -r requirements.txt
python app.py
```

### Predictor Service

```bash
cd predictor
pip install -r requirements.txt
python predictor_service.py
```

### Scheduler Service

```bash
cd scheduler
pip install -r requirements.txt
python green_scheduler.py
```

### Dashboard

```bash
cd dashboard
npm install
npm start
```

### Docker

```bash
docker build -t energy-api ./energy_api
docker build -t predictor ./predictor
docker build -t green-scheduler ./scheduler
docker build -t dashboard ./dashboard
```

### Kubernetes

```bash
kubectl apply -f k8s/
```

---

## 📌 Future Enhancements

* Real renewable energy API integration
* Improved LSTM-based renewable energy prediction
* Live workload migration across clusters
* Battery degradation modeling
* Carbon intensity-aware scheduling
* Reinforcement Learning-based scheduler
* Multi-cloud deployment support

---

## 📖 Research Motivation

Cloud datacenters account for a significant share of global electricity consumption. This project explores how renewable-aware intelligent scheduling can reduce operational costs and carbon emissions while maintaining service performance through AI-based optimization.

---

## 👨‍💻 Authors

**Challa Abhiram**
B.Tech Artificial Intelligence Engineering
Amrita Vishwa Vidyapeetham

**Rao Snehin**
Amrita Vishwa Vidyapeetham

**Akhil Kuchibhotla**
Amrita Vishwa Vidyapeetham

---

## 📜 License

This project is intended for academic and research purposes. Feel free to use and extend it with proper attribution.
