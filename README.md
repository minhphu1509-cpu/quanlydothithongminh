# UrbanPulse - Smart Urban Management Platform

> Connecting citizens, optimizing operations, elevating urban life

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue)](https://www.typescriptlang.org/)
[![Go](https://img.shields.io/badge/Go-1.21-00ADD8)](https://golang.org/)
[![Python](https://img.shields.io/badge/Python-3.11-yellow)](https://www.python.org/)

## Overview

UrbanPulse is a comprehensive smart city software ecosystem that integrates IoT, Big Data, and AI to connect government and citizens. The platform enables real-time infrastructure monitoring, automated incident reporting, and online public services.

### Key Features

- **Citizen Reporting System (CRS):** Citizens can report incidents (potholes, waste, security) with images/video and GPS location
- **IoT Infrastructure Monitoring:** Real-time dashboard displaying IoT sensor status (air quality, traffic, water levels) on GIS maps
- **AI-Driven Incident Dispatch:** Automated dispatch of authorities based on incident severity and geographic location

### Target Audience

- City government
- Urban residents
- Infrastructure operators (electricity, water, traffic)
- Emergency response teams

## Architecture

```mermaid
graph TD
  Client[Mobile/Web Client] --> CDN
  CDN --> WAF[Web App Firewall]
  WAF --> LB[Load Balancer]
  LB --> APIGW[API Gateway / GraphQL]
  
  subgraph Microservices Cluster
    APIGW --> AuthSvc[Auth Service]
    APIGW --> ReportSvc[Citizen Report Service]
    APIGW --> IoTSvc[IoT Ingestion Service]
    APIGW --> AISvc[AI Analytics Service]
    
    IoTSvc -- Pub/Sub --> Kafka
    Kafka --> DataProcess[Data Processor]
    DataProcess --> InfluxDB[(InfluxDB)]
    
    ReportSvc --> Postgres[(PostgreSQL)]
    ReportSvc --> S3[(AWS S3 Media)]
  end
  
  AISvc --> Postgres
```

## Tech Stack

### Backend
- **Microservices:** Golang (High performance), Node.js (BFF), Python (AI/ML)
- **Communication:** gRPC (Internal), GraphQL (Public API)
- **Databases:** PostgreSQL, MongoDB, InfluxDB, Redis

### Frontend
- **Web:** Next.js 14 (TypeScript, TailwindCSS)
- **Mobile:** React Native
- **Maps:** Mapbox GL JS

### Infrastructure
- **Cloud:** AWS (EKS, MSK, S3)
- **Orchestration:** Kubernetes
- **Messaging:** Apache Kafka
- **CI/CD:** GitLab CI/CD, ArgoCD, SonarQube

## Project Structure

```
urbanpulse/
├── backend/
│   ├── services/
│   │   ├── auth-service/          # Golang - Authentication
│   │   ├── citizen-report-service/ # Golang - Citizen reporting
│   │   ├── iot-service/           # Golang - IoT ingestion
│   │   ├── ai-service/            # Python - AI/ML
│   │   └── api-gateway/           # Node.js - GraphQL gateway
│   └── shared/
│       ├── proto/                 # gRPC definitions
│       └── utils/                 # Shared utilities
├── frontend/
│   ├── web-portal/                # Next.js - Public portal
│   ├── admin-dashboard/           # Next.js - Admin dashboard
│   └── mobile-app/                # React Native - Mobile app
├── infrastructure/
│   ├── docker/                    # Docker configurations
│   ├── k8s/                       # Kubernetes manifests
│   └── terraform/                 # Infrastructure as Code
├── database/
│   ├── migrations/                # Database migrations
│   └── seeds/                     # Seed data
├── devops/
│   ├── ci-cd/                     # CI/CD pipelines
│   └── monitoring/                # Monitoring configs
└── docs/                          # Documentation
```

## Getting Started

### Prerequisites

- **Docker:** 24.0+
- **Docker Compose:** 2.20+
- **Node.js:** 20.x
- **Go:** 1.21+
- **Python:** 3.11+
- **kubectl:** 1.28+ (for K8s deployment)

### Quick Start (Development)

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-org/urbanpulse.git
   cd urbanpulse
   ```

2. **Set up environment variables:**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

3. **Start all services with Docker Compose:**
   ```bash
   docker-compose up -d
   ```

4. **Access the applications:**
   - Web Portal: http://localhost:3000
   - Admin Dashboard: http://localhost:3001
   - API Gateway (GraphQL): http://localhost:4000/graphql
   - GraphQL Playground: http://localhost:4000/playground

### Development Setup

#### Backend Services

**Auth Service (Golang):**
```bash
cd backend/services/auth-service
go mod download
go run main.go
```

**Citizen Report Service (Golang):**
```bash
cd backend/services/citizen-report-service
go mod download
go run main.go
```

**IoT Service (Golang):**
```bash
cd backend/services/iot-service
go mod download
go run main.go
```

**AI Service (Python):**
```bash
cd backend/services/ai-service
pip install -r requirements.txt
python main.py
```

**API Gateway (Node.js):**
```bash
cd backend/services/api-gateway
npm install
npm run dev
```

#### Frontend Applications

**Web Portal:**
```bash
cd frontend/web-portal
npm install
npm run dev
```

**Admin Dashboard:**
```bash
cd frontend/admin-dashboard
npm install
npm run dev
```

## Testing

### Unit Tests

**Golang Services:**
```bash
go test ./... -v -cover
```

**Python AI Service:**
```bash
pytest tests/ -v --cov
```

**Frontend:**
```bash
npm test
```

### Code Quality

```bash
# Run linting
npm run lint

# Run SonarQube analysis
sonar-scanner
```

### Integration Tests

```bash
# Start test environment
docker-compose -f docker-compose.test.yml up -d

# Run integration tests
npm run test:integration
```

## Deployment

### Docker

**Build all services:**
```bash
docker-compose build
```

**Push to registry:**
```bash
docker-compose push
```

### Kubernetes

**Apply manifests:**
```bash
kubectl apply -f infrastructure/k8s/
```

**Check deployment status:**
```bash
kubectl get pods -n urbanpulse
```

### CI/CD

The project uses GitLab CI/CD with the following stages:
1. **Code Analysis & Unit Test** - ESLint, SonarQube, Jest
2. **Build & Containerize** - Docker build and push
3. **Deploy to Staging** - ArgoCD GitOps deployment
4. **Integration Tests** - Automated testing
5. **Deploy to Production** - Blue-Green deployment

See [.gitlab-ci.yml](devops/ci-cd/gitlab-ci.yml) for details.

## Performance Targets

- **Response Time:** < 200ms (API calls)
- **Uptime:** 99.99%
- **Concurrent Users:** 10,000+
- **IoT Data Throughput:** 100,000 events/second

## Security

- **Authentication:** OAuth 2.0 / OpenID Connect
- **Authorization:** Role-Based Access Control (RBAC)
- **Encryption:** AES-256 (at rest), TLS 1.3 (in transit)
- **Compliance:** GDPR, Local Cyber Security Law
- **Security Standards:** OWASP Top 10 mitigation

## API Documentation

- **GraphQL API:** http://localhost:4000/playground
- **gRPC Services:** See [proto definitions](backend/shared/proto/)
- **REST API Docs:** http://localhost:4000/docs

## Monitoring & Logging

- **Metrics:** Prometheus + Grafana
- **Logging:** ELK Stack (Elasticsearch, Logstash, Kibana)
- **Tracing:** Jaeger
- **Alerting:** PagerDuty integration

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

- **Documentation:** [docs/](docs/)
- **Issues:** [GitHub Issues](https://github.com/your-org/urbanpulse/issues)
- **Email:** support@urbanpulse.io

## Acknowledgments

- Advisory board feedback incorporated into system design
- Based on modern smart city best practices
- Inspired by successful urban management platforms worldwide

---

*Generated by Quantum Architect - 17/1/2026*
