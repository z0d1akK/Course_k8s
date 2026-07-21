# Microservices Kubernetes Cluster

A complete microservices application deployed on Kubernetes with Minikube.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Services](#services)
- [Getting Started](#getting-started)
- [Accessing Services](#accessing-services)
- [Swagger API Documentation](#swagger-api-documentation)
- [Database Access](#database-access)
- [Kafka Management](#kafka-management)

## Overview

This repository contains a complete microservices-based application deployed on **Kubernetes** using **Minikube**. The cluster includes:

- **5 microservices** with required operations
- **KRaft-based Apache Kafka** for event streaming
- **PostgreSQL, MongoDB** for data persistence
- **Redis** for caching users and their payment cards
- **Ingress NGINX** for routing and API gateway
- **Swagger UI** for API documentation
- **Health checks and probes** for all services

## Prerequisites

Before you begin, ensure you have the following installed:

| Tool | Version | Purpose |
|------|---------|---------|
| **Minikube** | v1.30+ | Local Kubernetes cluster |
| **kubectl** | v1.27+ | Kubernetes CLI tool |
| **Docker** | 24.0+ | Container runtime |

## Services

| Service | Port | Type | Description                                      |
|---------|------|------|--------------------------------------------------|
| **gateway-service** | 8084 | ClusterIP | API Gateway and routing                          |
| **user-service** | 8081 | ClusterIP | User management and operating with payment cards |
| **order-service** | 8083 | ClusterIP | Order processing                                 |
| **payment-service** | 8085 | ClusterIP | Payment processing                               |
| **auth-service** | 8082 | ClusterIP | Authentication and JWT tokens                    |
| **kafka** | 9092, 29092, 29093 | ClusterIP | Apache Kafka with KRaft mode                     |
| **postgres** | 5438 | ClusterIP | PostgreSQL database                              |
| **mongodb** | 27017 | ClusterIP | MongoDB NoSQL database                           |
| **redis** | 6380 | ClusterIP | Redis cache and session storage                  |

## Getting Started

### 1. Start Minikube

```bash
# Start Minikube with sufficient resources
minikube start --cpus=4 --memory=8192 --driver=docker

# Verify cluster status
minikube status
```

### 2. Enable Ingress Controller

```bash
# Enable Ingress NGINX and wait for pods to be ready
minikube addons enable ingress
```

### 3. Deploy application

```bash
# Apply all resources using kustomization
kubectl apply -k ./

# Or apply individual resources
kubectl apply -f configmaps/
kubectl apply -f secrets/
```

### 4. Verify deployment

```bash
# Check all pods are running
kubectl get pods -n application

# Check services
kubectl get svc -n application

# Check ingress
kubectl get ingress -n application
```

## Accessing Services

### Using Ingress

Add to the bottom of the hosts file: 192.168.49.2 localhost.
Then access services via: http://localhost .

## Using Port-Forwarding

# Forward specific services

```bash
kubectl port-forward service/gateway-service 80:8084 -n application
```

## Swagger API Documentation

Access Swagger UI for API testing and documentation:

### Via Ingress

http://localhost/swagger-ui/index.html

### Via Port-Forward

http://localhost:8084/swagger-ui/index.html

## Database Access


### Port-forward to access PostgreSQL

```bash
kubectl port-forward service/postgres 5438:5438 -n application
```

### Port-forward to access MongoDB

```bash
kubectl port-forward service/mongodb 27017:27017 -n application
```

### Port-forward to access Redis

```bash
kubectl port-forward service/redis 6380:6380 -n application
```

## Kafka Management

### Port-forward for Kafka

```bash
kubectl port-forward service/kafka 9092:9092 -n application
```

### List topics

```bash
kubectl exec -it deployment/kafka -n application -- /opt/kafka/bin/kafka-broker-api-versions.sh --bootstrap-server localhost:9092
```

### Describe topics

```bash
kubectl exec -it deployment/kafka -n application -- /opt/kafka/bin/kafka-topics.sh --describe --bootstrap-server localhost:9092
```

## Kafka Configuration
#### 1. KRaft Mode: Using integrated controller
#### 2. Node ID: 1
### Listeners:
#### INTERNAL: kafka:29092
#### EXTERNAL: localhost:9092
#### CONTROLLER: localhost:29093
### Storage: Persistent Volume Claim (5Gi)
