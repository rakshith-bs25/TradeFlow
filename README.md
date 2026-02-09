# TradeFlow

TradeFlow is a **modular monolith ERP + E-commerce full-stack project** built with **Spring Boot**, **React + Vite**, **PostgreSQL**, and **Docker**.  
It is designed as a **portfolio-ready project** to showcase backend, frontend, DevOps, and AI integration skills.

---

## Project Structure
tradeflow/

├── tradeflow-common/
├── tradeflow-auth/
├── tradeflow-modules/
│ ├── tradeflow-inventory/
│ ├── tradeflow-orders/
│ ├── tradeflow-finance/
│ └── tradeflow-ai/
├── tradeflow-app/
├── tradeflow-frontend/
├── docker-compose.yml
├── pom.xml
└── README.md


---

## Prerequisites

- Java 17+
- Maven 3.8+
- Node.js 18+
- Docker & Docker Compose
- PostgreSQL (handled via Docker)

---

## Getting Started

1. Clone the repository:

```bash
git clone <repo-url>
cd tradeflow

## Build backend:
cd tradeflow-app
mvn clean install


## Build frontend:
cd ../tradeflow-frontend
npm install
npm run dev

## Run all services with Docker Compose:
docker-compose up --build

## Verify endpoints:
Backend hello: http://localhost:8080/api/auth/hello
Inventory module: http://localhost:8080/api/inventory/hello
Frontend: http://localhost:5173/

##Features
Modular monolith backend
Multi-module architecture: auth, inventory, orders, finance, AI
Frontend built with React + Vite
REST API integration
Role-based login system placeholder
Dockerized environment
Future AI integration ready

##Future Enhancements
JWT authentication and multi-role login
Full ERP dashboards for departments
Shop/E-commerce module with product catalog
AI recommendations / predictions module
CI/CD pipeline integration