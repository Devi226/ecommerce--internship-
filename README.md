# Ecommerce Microservices Platform - Internship
Student: Devi - Week 1 & 2

## Week 1 - Scalable Architecture Design
Microservices architecture designed for high-traffic e-commerce handling 10k+ users.

**Components:**
- API Gateway: Kong (routing, auth, rate-limiting)
- Services: User, Product, Cart, Order, Payment, Inventory, Notification, Search
- Databases: PostgreSQL (orders), MongoDB (products), Redis (cache), Elasticsearch (search)
- Messaging: Kafka for async communication
- Infra: Docker, Kubernetes EKS, AWS, GitHub Actions CI/CD, Prometheus+Grafana

**Data Flow:**
- Registration: User -> Gateway -> User Service -> DB -> Kafka -> Notification
- Browsing: User -> Gateway -> Product Service (Redis Cache)
- Order: Checkout -> Order Service (Saga Pattern) -> Inventory Reserve -> Payment -> Confirmation

**Security:** JWT 15min, RBAC, AES-256, TLS 1.3, Rate Limiting, PCI-DSS, GDPR

## Week 2 - Project Plan
12-week Agile sprints, tech stack setup, CI/CD pipeline implementation.

Elevate Labs Internship
