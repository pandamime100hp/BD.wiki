## Project Requirements Document: Train Management Platform (TMP)

#### Version 1.0
#### Date: 2025-03-19

***

### 1. Introduction
The goal is to develop a Train Management Platform (TMP) to compete with systems like DB. The platform will manage train availability, live status, bookings, analytics, and customer-facing features. The project will be built by a solo developer using Python/Django and modern DevOps practices.

### 2. Objectives
* Provide real-time train tracking, booking, and analytics.
* Enable admin oversight of aggregated data (e.g., occupancy, delays).
* Ensure scalability, security, and reliability via microservices and event-driven architecture.

### 3. Functional Requirements
3.1 **Core Features**
- User Roles:
  - End Users: View live train status, book tickets, manage bookings.
  - Admins: Manage trains, view aggregated metrics (e.g., revenue, delays), configure systems.
- Train Management:
  - CRUD operations for trains (types, schedules, capacity).
  - Live location/status updates via GPS integration (mocked initially).
- Booking System:
  - Seat selection, payment integration (Stripe/PayPal), ticket generation (PDF/email).
- Analytics Dashboard:
  - Metrics: Occupancy rates, revenue, delays, popular routes.
  - Visualizations: Charts/graphs (using libraries like D3.js or Chart.js).
- Notifications:
  - Subscription-based alerts for delays, booking confirmations, and promotions (email/SMS).

3.2 **Non-Functional Requirements**
* Performance: <2s response time for critical endpoints.
* Scalability: Handle 10k+ concurrent users via Kubernetes auto-scaling.
* Security: Comply with GDPR, encrypt PII, and prevent SQLi/XSS.
* Uptime: 99.9% SLA with Kubernetes health checks.

### 4. Technical Stack
4.1 **Backend**
- Language: Python 3.10+
- Framework: Django (REST API using Django REST Framework).
- Database: PostgreSQL (hosted on AWS RDS or similar).
- Event Bus: RabbitMQ for event-driven communication (e.g., booking confirmations, status updates).
- Microservices:
  - User Service: Authentication/authorization (OAuth2/JWT).
  - Train Service: Manages train data and schedules.
  - Booking Service: Handles ticket reservations.
  - Analytics Service: Aggregates metrics.
  - Notification Service: Sends alerts via email/SMS.

4.2 **Frontend**
* Framework: Vue 3 (Composition API).
* Styling: Tailwind CSS for responsive UI.
* State Management: Pinia.
* Real-Time Updates: WebSockets (Django Channels).

4.3 **Infrastructure**
* Containerization: Docker for each microservice.
* Orchestration: Kubernetes (minikube for local dev, EKS/GKE for prod).
* CI/CD: GitHub Actions for automated testing, Docker builds, and deployment.

### 5. Security Requirements
- Authentication: JWT with refresh tokens.
- Authorization: Role-based access control (RBAC).
- Data Protection:
  - Encrypt sensitive data at rest (AES-256) and in transit (TLS 1.3).
  - Sanitize inputs to prevent SQLi/XSS.
- Rate Limiting: Use Django Ratelimit for API endpoints.
- Audit Logs: Track admin actions and critical user events.

### 6. Testing & Quality
* Unit Tests: pytest with ~90% coverage (mocked DB/APIs).
* Integration Tests: Test inter-service communication (e.g., booking → notification).
* E2E Tests: Cypress for frontend workflows.
* Coverage Reports: Generate via coverage.py in CI.

### 7. DevOps & Deployment
- Docker: Multi-stage builds for optimized images.
- Kubernetes:
  - Helm charts for service deployment.
  - ConfigMaps/Secrets for environment variables.
- Monitoring: Prometheus/Grafana for metrics.
- CI/CD Pipeline:
  - GitHub Actions workflows for:
    - Linting (Flake8, ESLint).
    - Automated tests on PRs.
    - Deployment to staging/prod via Kubernetes.

### 8. Documentation & Project Management
- GitHub Setup:
  - Issue templates for bugs, features, and documentation.
  - PR templates with checklists (e.g., tests, docs).
- API Docs: Swagger/OpenAPI.
- Runbook: Deployment/rollback instructions.
- ADR (Architectural Decision Records): Key design choices.

### 9. Risks & Mitigations
* Complexity: Start with a monolithic Django app and incrementally split into microservices.
* Security: Conduct OWASP ZAP scans and penetration testing.
* Scalability: Use Kubernetes Horizontal Pod Autoscaler (HPA).