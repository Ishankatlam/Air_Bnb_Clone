# Air_Bnb_Clone

# LinkedIn Clone - Distributed Social Networking Platform

A production-inspired **LinkedIn Clone** built using **Spring Boot Microservices** that demonstrates scalable backend architecture, event-driven communication, graph database modeling, and cloud-native deployment practices.

This project was designed to explore how modern distributed systems are built by decomposing a social networking platform into independent services that communicate asynchronously while remaining scalable and fault tolerant.

---

## Features

### User Management
- User Registration & Login
- JWT Authentication
- Role-based Authorization
- Profile Management

### Professional Network
- Send Connection Requests
- Accept / Reject Requests
- First-degree Connections
- Second-degree Connections
- Third-degree Connections

### Posts
- Create Posts
- Upload Images
- Like Posts
- View Feed

### Notifications
- Connection Request Notifications
- Like Notifications
- New Post Notifications

### Media Upload
- Cloudinary Integration
- Image Management

---

## Architecture

The application follows a **Microservices Architecture**, where each business capability is isolated into an independent service.

### Services

- API Gateway
- User Service
- Post Service
- Connection Service
- Notification Service
- Upload Service
- Service Registry
- Config Server

Each service owns its own database and communicates through REST APIs and Apache Kafka.

---

## Tech Stack

### Backend

- Java 21
- Spring Boot
- Spring Cloud
- Spring Security
- Spring Data JPA
- Hibernate

### Databases

- MySQL
- Neo4j

### Messaging

- Apache Kafka

### Authentication

- JWT
- Spring Security

### Cloud & DevOps

- Docker
- Kubernetes
- GitHub Actions
- ELK Stack
- Zipkin

### Storage

- Cloudinary

---

## System Architecture

(Add your architecture image here)

```
docs/architecture.png
```

---

## Why Microservices?

Instead of building one monolithic application, the platform is divided into independent services.

Benefits:

- Independent deployment
- Better scalability
- Fault isolation
- Easier maintenance
- Modular codebase
- Technology flexibility

---

## Why Neo4j?

Professional networking requires frequent traversal of user relationships.

Example:

```
User A
   |
 User B
   |
 User C
```

Finding:

- 1st-degree connections
- 2nd-degree connections
- Mutual connections

is expensive using relational joins.

Neo4j models users as nodes and relationships as edges, enabling efficient graph traversal for professional networking.

---

## Event-Driven Architecture

Apache Kafka is used to decouple services.

### Events

- User Connected
- Connection Accepted
- Post Created
- Post Liked

These events are consumed by the Notification Service to generate real-time notifications.

Example Flow

User creates a post

↓

Post Service

↓

Kafka Topic

↓

Notification Service

↓

Followers receive notifications

---

## Security

- JWT Authentication
- Stateless Sessions
- Spring Security Filters
- Role-based Authorization
- API Gateway Authentication

---

## Observability

### ELK Stack

- Centralized Logging

### Zipkin

- Distributed Tracing

These tools help monitor requests flowing through multiple microservices.

---

## Deployment

Containerized using Docker.

Deployed on Kubernetes.

CI/CD automated using GitHub Actions.

---

## API Modules

### User

- Register
- Login
- Update Profile

### Connections

- Send Request
- Accept Request
- Reject Request
- View Connections

### Posts

- Create Post
- Like Post
- Upload Image

### Notifications

- View Notifications

---

## Project Structure

```
linkedin-clone/

├── api-gateway
├── user-service
├── post-service
├── connection-service
├── notification-service
├── upload-service
├── service-registry
├── config-server
├── docker
├── kubernetes
├── docs
└── README.md
```

---

## Future Improvements

- WebSockets for real-time notifications
- Redis Caching
- Elasticsearch Search
- OAuth2 Login (Google & GitHub)
- Recommendation Engine
- Friend Suggestions
- Feed Ranking Algorithm

---

## Learning Outcomes

Through this project I learned:

- Microservices Architecture
- Spring Cloud
- API Gateway
- Service Discovery
- Distributed Communication
- Event-Driven Systems
- Apache Kafka
- Neo4j Graph Database
- Docker & Kubernetes
- CI/CD Pipelines
- Distributed Tracing
- Centralized Logging
- Cloud-native Backend Development

---

## Screenshots

### Architecture

(Add architecture image)

### Kubernetes Deployment

(Add screenshot)

### API Testing

(Add Postman screenshot)

### Kafka

(Add Kafka dashboard screenshot)

### ELK

(Add Kibana screenshot)

---

## Author

**Ishan Katlam**

Java Backend Developer

Spring Boot • Microservices • Kafka • Kubernetes • Neo4j
