# System Design Document for Gateway Microservice

---

## Table of Contents

1. [Introduction](#1-introduction)
   - 1.1 [Purpose](#11-purpose)
   - 1.2 [Scope](#12-scope)
   - 1.3 [Overview](#13-overview)
2. [Architecture Design](#2-architecture-design)
   - 2.1 [High-Level Architecture](#21-high-level-architecture)
   - 2.2 [Component Interactions](#22-component-interactions)
   - 2.3 [Gateway and Workers Interaction](#23-gateway-and-workers-interaction)
   - 2.4 [Chat Flow](#24-chat-flow)
   - 2.5 [Sequence Diagrams](#25-sequence-diagrams)
     - 2.5.1 [API Request Handling](#251-api-request-handling)
     - 2.5.2 [Authentication Flow](#252-authentication-flow)
     - 2.5.3 [Billing Process](#253-billing-process)
     - 2.5.4 [Chat Interaction Flow](#254-chat-interaction-flow)
3. [Data Flow Mapping](#3-data-flow-mapping)
   - 3.1 [Data Sources and Sinks](#31-data-sources-and-sinks)
   - 3.2 [Data Processing Steps](#32-data-processing-steps)
   - 3.3 [Potential Bottlenecks and Mitigation](#33-potential-bottlenecks-and-mitigation)
4. [Microservices Communication](#4-microservices-communication)
   - 4.1 [Communication Protocols](#41-communication-protocols)
   - 4.2 [Data Serialization Formats](#42-data-serialization-formats)
5. [Technology Stack Confirmation](#5-technology-stack-confirmation)
   - 5.1 [Chosen Tech Stack](#51-chosen-tech-stack)
   - 5.2 [Justification Against Requirements](#52-justification-against-requirements)
   - 5.3 [Alternative Technologies](#53-alternative-technologies)
6. [Conclusion](#6-conclusion)
7. [Appendices](#7-appendices)
   - 7.1 [Diagrams](#71-diagrams)
   - 7.2 [References](#72-references)

---

## 1. Introduction

### 1.1 Purpose

The purpose of this document is to outline the architecture and design decisions for the **Gateway Microservice** in the Zelara project. The Gateway Microservice serves as the central point for handling all incoming API requests, managing authentication and authorization, routing to various Worker Services, and integrating billing functionalities using Stripe. Additionally, it ensures that the Gateway Microservice meets enterprise-level standards in terms of performance, security, scalability, and compliance. This document also details how the Gateway Microservice interacts with Worker Services, each of which maintains its own MongoDB database, and explains the **Chat Flow**, illustrating how all components work together in conversational interactions.

### 1.2 Scope

This document covers:

- High-level architecture diagrams illustrating interactions between the Gateway, Workers, Databases, and External Services.
- Component interactions, specifically focusing on how the Gateway Microservice and Worker Services interact.
- Detailed explanation of the **Chat Flow**, demonstrating how the system handles conversational interactions.
- Sequence diagrams for critical operations such as API requests, authentication, billing, and Gateway-Worker interactions.
- Data flow mapping between components, identifying data sources, data processing steps, and potential bottlenecks.
- Communication protocols and data serialization formats between microservices.
- Confirmation and validation of the chosen technology stack against project requirements.
- Justifications for architectural decisions and considerations of alternative technologies.

### 1.3 Overview

The Gateway Microservice is a crucial component of the Zelara system, acting as the entry point for clients and managing the flow of data and requests throughout the system. It ensures secure, efficient, and reliable communication between clients, Worker Services, databases, and external APIs. By implementing enterprise-level standards, the Gateway Microservice aims to provide high performance, robust security, scalability, and compliance with industry regulations. Each Worker Service is designed to perform specific tasks and maintains its own MongoDB database to store data relevant to its functionality. For user data, preferences, and other client-gateway level information, a group of PostgreSQL databases is used to ensure data integrity, security, and structure.

---

## 2. Architecture Design

### 2.1 High-Level Architecture

**High-Level Architecture Diagram**

```mermaid
flowchart LR
    subgraph Clients
        direction TB
        WebApp[Web App]
        MobileApp[Mobile App]
    end

    subgraph Gateway
        APIGateway[Gateway Microservice]
    end

    subgraph Workers
        PlantWorker[Zelara-Plant]
        WeatherWorker[Zelara-Weather]
        NewsWorker[Zelara-News]
        GPTWorker[Zelara-GPT]
    end

    subgraph Databases
        PlantDB[(MongoDB - Zelara-Plant)]
        WeatherDB[(MongoDB - Zelara-Weather)]
        NewsDB[(MongoDB - Zelara-News)]
        GPTDB[(MongoDB - Zelara-GPT)]
        Redis[(Redis)]
        UserDB[(PostgreSQL - Users & Preferences)]
    end

    subgraph ExternalServices
        Stripe[Stripe]
        OpenWeather[OpenWeather API]
        Kindwise[Kindwise API]
        OpenAI[OpenAI API]
    end

    WebApp --> APIGateway
    MobileApp --> APIGateway
    APIGateway --> PlantWorker
    APIGateway --> WeatherWorker
    APIGateway --> NewsWorker
    APIGateway --> GPTWorker
    APIGateway --> Redis
    APIGateway --> Stripe
    APIGateway --> UserDB
    PlantWorker --> PlantDB
    WeatherWorker --> WeatherDB
    NewsWorker --> NewsDB
    GPTWorker --> GPTDB
    PlantWorker --> Kindwise
    WeatherWorker --> OpenWeather
    GPTWorker --> OpenAI
```

### 2.2 Component Interactions

- **Clients** (Web App and Mobile App) interact with the system via the **Gateway Microservice**.
- The **Gateway Microservice** handles authentication, authorization, rate limiting, caching, and routes requests to the appropriate **Worker Services**.
- **Worker Services** (Zelara-Plant, Zelara-Weather, Zelara-News, Zelara-GPT) perform specialized tasks and maintain their own **MongoDB** databases.
- **Worker Services** communicate with external APIs (e.g., Kindwise, OpenWeather, OpenAI) as needed.
- **Databases**:
  - Each **Worker Service** has its own **MongoDB** instance to store data relevant to its functionality.
  - **UserDB** (PostgreSQL) stores user credentials, preferences, and subscription statuses.
  - **Redis** is used by the Gateway for caching and rate limiting.
- **External Services** like **Stripe** are used for billing, and APIs like **OpenWeather**, **Kindwise**, and **OpenAI** provide external data.

### 2.3 Gateway and Workers Interaction

#### Interaction Flow

1. **Request Reception**: Client sends an API request or chat message to the Gateway.
2. **Authentication & Authorization**: Gateway verifies JWT token and user permissions using **UserDB**.
3. **Billing and Feature Access Check**: Gateway checks user's subscription status via **UserDB** and determines accessible features.
4. **Request Parsing**: Gateway interprets the request or chat message to determine the required action.
5. **Request Routing**: Gateway routes the request to the appropriate Worker Service(s).
6. **Worker Processing**:
   - Worker Service processes the request asynchronously.
   - Worker stores the task status and results in its own MongoDB database.
7. **Result Aggregation** (if necessary):
   - Gateway may need to combine results from multiple Worker Services.
8. **Response Delivery**: Gateway sends the final response back to the client.

#### Key Considerations

- **Asynchronous Processing**: Workers may take varying amounts of time to process tasks. The Gateway ensures non-blocking operations.
- **Task Tracking**: Each Worker Service provides a task ID to the Gateway upon task initiation, which the Gateway uses to monitor progress.
- **Data Isolation**: Worker Services use MongoDB for unstructured data, while the Gateway uses PostgreSQL for structured user data and preferences.
- **Chat Context Management**: Gateway manages the conversational context, especially when interacting with the GPTWorker.

### 2.4 Chat Flow

The **Chat Flow** illustrates how the system handles conversational interactions between the client and the various services, particularly focusing on the GPTWorker, which leverages the OpenAI API for advanced natural language processing.

#### Chat Interaction Steps

1. **User Message Submission**:
   - Client sends a chat message to the Gateway.
2. **Authentication & Authorization**:
   - Gateway verifies the user's identity and permissions using **UserDB**.
3. **Context Retrieval**:
   - Gateway retrieves the conversation history and context from **GPTDB** or cache.
4. **Intent Analysis**:
   - Gateway or GPTWorker analyzes the message to determine user intent.
5. **Service Determination**:
   - Based on the intent, Gateway decides which Worker Services need to be involved (e.g., WeatherWorker for weather inquiries).
6. **Request Dispatch**:
   - Gateway sends the message and context to the appropriate Worker Services.
7. **Worker Processing**:
   - Each Worker Service processes the request and returns a response.
   - GPTWorker may generate or refine responses using OpenAI API.
8. **Response Aggregation**:
   - Gateway aggregates responses from multiple Worker Services if necessary.
9. **Context Update**:
   - Gateway updates the conversation context in **GPTDB** for future interactions.
10. **Response Delivery**:
    - Gateway sends the final response back to the client.

#### Chat Flow Diagram

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant GPTWorker
    participant OtherWorker
    participant GPTDB
    participant UserDB

    Client->>Gateway: Send Chat Message
    Gateway->>Gateway: Authenticate & Retrieve Context (UserDB & GPTDB)
    Gateway->>GPTWorker: Analyze Intent
    GPTWorker->>GPTDB: Retrieve Conversation History
    GPTWorker->>Gateway: Intent Identified
    Gateway->>OtherWorker: Forward Request (if needed)
    OtherWorker->>OtherWorkerDB: Process Request
    OtherWorker-->>Gateway: Response Data
    Gateway->>GPTWorker: Generate Response
    GPTWorker->>OpenAI: Process via OpenAI API
    OpenAI-->>GPTWorker: Generated Text
    GPTWorker->>GPTDB: Update Conversation History
    GPTWorker-->>Gateway: Final Response
    Gateway-->>Client: Send Response
```

### 2.5 Sequence Diagrams

#### 2.5.1 API Request Handling

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant Worker
    participant Redis
    participant WorkerDB
    participant UserDB

    Client->>Gateway: API Request
    Gateway->>UserDB: Authenticate & Authorize
    Gateway->>Redis: Check Rate Limit
    alt Rate Limit Exceeded
        Gateway-->>Client: 429 Too Many Requests
    else Rate Limit OK
        Gateway->>Worker: Forward Request
        Worker->>WorkerDB: Process Task & Store Status
        Worker-->>Gateway: Task ID
        loop Monitor Task
            Gateway->>WorkerDB: Check Task Status
            WorkerDB-->>Gateway: Task Not Complete
        end
        WorkerDB-->>Gateway: Task Complete & Result
        Gateway-->>Client: Response with Result
    end
```

#### 2.5.2 Authentication Flow

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant UserDB

    Client->>Gateway: Submit Credentials
    Gateway->>UserDB: Validate Credentials
    UserDB-->>Gateway: Authentication Result
    alt Credentials Valid
        Gateway->>Gateway: Generate JWT Token
        Gateway-->>Client: JWT Token
    else Credentials Invalid
        Gateway-->>Client: 401 Unauthorized
    end
```

#### 2.5.3 Billing Process

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant Stripe
    participant UserDB

    Client->>Gateway: Initiate Subscription Upgrade
    Gateway->>Stripe: Create Checkout Session
    Stripe-->>Gateway: Checkout Session URL
    Gateway-->>Client: Redirect to Stripe Checkout
    Client->>Stripe: Complete Payment
    Stripe-->>Client: Payment Confirmation
    Stripe->>Gateway: Webhook Notification
    Gateway->>UserDB: Update Subscription Status
    Gateway-->>Client: Subscription Confirmation
```

#### 2.5.4 Chat Interaction Flow

(Refer to the **Chat Flow Diagram** in [Section 2.4](#24-chat-flow).)

---

## 3. Data Flow Mapping

### 3.1 Data Sources and Sinks

- **Data Sources**:
  - Client requests and chat messages
  - User input
  - External APIs (OpenWeather, Kindwise, OpenAI)
  - Stripe webhooks

- **Data Processing Components**:
  - Gateway Microservice
  - Worker Services
  - Databases:
    - **UserDB** (PostgreSQL) for user data and preferences
    - **Worker-specific MongoDB** instances
    - **Redis** for caching and rate limiting

- **Data Sinks**:
  - Responses back to clients
  - Stored data in Worker MongoDB databases
  - User data and preferences in PostgreSQL (**UserDB**)
  - Cached data in Redis
  - Conversation history in **GPTDB**
  - Logs and monitoring systems

### 3.2 Data Processing Steps

1. **Client Interaction**:
   - Client sends a request or chat message to the Gateway Microservice.
   - Gateway authenticates the user and checks subscription status using **UserDB**.

2. **Request Parsing and Intent Analysis**:
   - Gateway parses the request or message.
   - Determines user intent and required Worker Services.

3. **Request Routing**:
   - Gateway forwards the request to the appropriate Worker Service(s).

4. **Worker Processing**:
   - Worker Services start processing the task asynchronously.
   - Workers store task status and results in their MongoDB databases.
   - For chat interactions, GPTWorker interacts with OpenAI API.

5. **Result Aggregation**:
   - Gateway collects responses from Worker Services.
   - Aggregates or refines responses as needed.

6. **Context Management**:
   - Updates conversation context in **GPTDB** for chat interactions.

7. **Response Delivery**:
   - Gateway sends the final response back to the client.

### 3.3 Potential Bottlenecks and Mitigation

- **Latency in Worker Processing**:
  - *Mitigation*: Implement asynchronous processing and provide real-time updates to clients about task status.

- **Gateway Overload**:
  - *Mitigation*: Scale the Gateway horizontally and use efficient load balancing.

- **Database Performance**:
  - *Mitigation*:
    - Optimize PostgreSQL (**UserDB**) with indexing, query optimization, and proper normalization.
    - Optimize Worker MongoDB instances with indexing and consider sharding if necessary.

- **Monitoring Overhead**:
  - *Mitigation*: Use event-driven mechanisms or message queues (e.g., RabbitMQ) for Workers to notify Gateway upon task completion.

- **Chat Context Size**:
  - *Mitigation*: Implement context windowing to limit the amount of data processed in each interaction.

---

## 4. Microservices Communication

### 4.1 Communication Protocols

- **Between Clients and Gateway**:
  - **Protocol**: HTTPS RESTful API and WebSockets for real-time communication.
  - **Security**: TLS encryption; JWT for authentication.

- **Between Gateway and Worker Services**:
  - **Protocol**: HTTPS RESTful API.
  - **Security**: Internal network security measures; API keys or tokens for authentication.

- **Between Gateway and Databases**:
  - **PostgreSQL (UserDB)**:
    - **Protocol**: PostgreSQL native protocol over TLS.
    - **Security**: Encrypted connections with authentication and role-based access control.
  - **Redis**:
    - **Protocol**: Redis protocol over TLS.
    - **Security**: Authentication and access control lists (ACLs).

- **Between Workers and Their Databases**:
  - **MongoDB**:
    - **Protocol**: MongoDB wire protocol over TLS.
    - **Security**: Encrypted connections with authentication.

- **Between Workers and External APIs**:
  - **Protocol**: HTTPS RESTful API.
  - **Security**: API keys, OAuth tokens, TLS encryption.

### 4.2 Data Serialization Formats

- **JSON**:
  - Used for API communication between services and clients.
  - Human-readable and widely supported.

- **Protocol Buffers** (Optional):
  - Could be used for internal communication if performance becomes critical.
  - More efficient serialization but adds complexity.

---

## 5. Technology Stack Confirmation

### 5.1 Chosen Tech Stack

- **Programming Language**: Node.js
- **Framework**: Express.js
- **Databases**:
  - **PostgreSQL**: Used by the Gateway for user data, preferences, and subscription statuses (**UserDB**).
  - **MongoDB**: Each Worker Service uses its own instance for unstructured data.
  - **Redis**: Used by the Gateway for caching and rate limiting.
- **Containerization**: Docker, Docker Compose
- **External Services**:
  - **Stripe**: Billing and subscription management.
  - **OpenWeather API**: Environmental data.
  - **Kindwise API**: Plant identification.
  - **OpenAI API**: Advanced NLP capabilities for GPTWorker.
- **Tools**:
  - **JWT**: Authentication tokens.
  - **TLS/SSL**: Encryption.
  - **Monitoring**: Prometheus, Grafana.
  - **WebSockets**: For real-time communication in chat interactions.

### 5.2 Justification Against Requirements

- **Node.js and Express.js**:
  - **Performance**: Efficient handling of concurrent requests and asynchronous operations.
  - **Scalability**: Supports horizontal scaling.
  - **Community Support**: Large ecosystem of packages and libraries.

- **PostgreSQL (UserDB)**:
  - **Security**: Strong security features, including role-based access control and encrypted connections.
  - **Data Integrity**: ACID-compliant transactions ensure data consistency.
  - **Structure**: Suitable for structured data like user profiles and preferences.

- **MongoDB (Worker Databases)**:
  - **Flexibility**: Suitable for storing unstructured or semi-structured data.
  - **Data Isolation**: Each Worker Service maintains its own database.
  - **Scalability**: Supports sharding and replication.

- **Redis**:
  - **Performance**: Ideal for caching and rate limiting.
  - **Simplicity**: Easy integration with Node.js.

- **Docker**:
  - **Consistency**: Ensures uniform environments across development, testing, and production.
  - **Scalability**: Simplifies deployment and scaling of microservices.

- **External APIs**:
  - **Stripe**: Reliable and compliant payment processing.
  - **OpenWeather, Kindwise, OpenAI**: Provide specialized data and functionalities.

### 5.3 Alternative Technologies

- **Programming Languages**:
  - **Go**:
    - *Pros*: High performance, efficient concurrency.
    - *Cons*: Smaller ecosystem for web applications compared to Node.js.
  - **Python**:
    - *Pros*: Strong in data processing.
    - *Cons*: Less performant in handling concurrent requests compared to Node.js.

- **Frameworks**:
  - **Fastify**:
    - *Pros*: Faster than Express.js.
    - *Cons*: Less mature ecosystem.

- **Databases**:
  - **MySQL**:
    - *Pros*: High performance for read-heavy workloads.
    - *Cons*: Less advanced features compared to PostgreSQL.

- **Message Queues**:
  - **RabbitMQ or Kafka**:
    - Could be introduced for better asynchronous communication between Gateway and Workers.

- **Communication Protocols**:
  - **gRPC**:
    - *Pros*: High performance, efficient binary protocol.
    - *Cons*: Increased complexity, less human-readable.

**Decision**:

The current tech stack offers the best balance between performance, security, scalability, community support, and developer familiarity. PostgreSQL is chosen for user data due to its robustness, security features, and ability to handle structured data efficiently. MongoDB is retained for Worker Services where flexibility for unstructured data is beneficial. Alternative technologies may be considered in the future if requirements change.

---

## 6. Conclusion

The Gateway Microservice is designed to act as the central hub of the Zelara system, efficiently managing client requests, authentication, authorization, billing, and communication with Worker Services. By utilizing PostgreSQL for user data and preferences, we enhance data security, integrity, and structure at the client-gateway level. Worker Services maintain their own MongoDB databases for flexibility with unstructured data. The architecture ensures:

- **Scalability**: Ability to handle increased load through horizontal scaling.
- **Security**: Robust authentication, authorization, and compliance with industry standards.
- **Performance**: Efficient handling of API requests and chat interactions with low latency.
- **Reliability**: Fault tolerance and disaster recovery strategies in place.
- **Compliance**: Adherence to regulatory requirements like GDPR and PCI DSS.

This design provides a solid foundation for current needs and is flexible enough to adapt to future requirements.

---

## 7. Appendices

### 7.1 Diagrams

#### High-Level Architecture Diagram

(Refer to the diagram in [Section 2.1](#21-high-level-architecture).)

#### Sequence Diagram: API Request Handling

(Refer to the diagram in [Section 2.5.1](#251-api-request-handling).)

#### Sequence Diagram: Authentication Flow

(Refer to the diagram in [Section 2.5.2](#252-authentication-flow).)

#### Sequence Diagram: Billing Process

(Refer to the diagram in [Section 2.5.3](#253-billing-process).)

#### Sequence Diagram: Chat Interaction Flow

(Refer to the diagram in [Section 2.4](#24-chat-flow).)

### 7.2 References

- **Node.js Documentation**: [https://nodejs.org/en/docs/](https://nodejs.org/en/docs/)
- **Express.js Documentation**: [https://expressjs.com/](https://expressjs.com/)
- **PostgreSQL Documentation**: [https://www.postgresql.org/docs/](https://www.postgresql.org/docs/)
- **MongoDB Documentation**: [https://docs.mongodb.com/](https://docs.mongodb.com/)
- **Redis Documentation**: [https://redis.io/documentation](https://redis.io/documentation)
- **Stripe API Documentation**: [https://stripe.com/docs/api](https://stripe.com/docs/api)
- **OpenWeather API Documentation**: [https://openweathermap.org/api](https://openweathermap.org/api)
- **Kindwise API Documentation**: [https://plant.id/api/](https://plant.id/api/)
- **OpenAI API Documentation**: [https://platform.openai.com/docs/api-reference](https://platform.openai.com/docs/api-reference)
- **Docker Documentation**: [https://docs.docker.com/](https://docs.docker.com/)
- **JWT Documentation**: [https://jwt.io/introduction/](https://jwt.io/introduction/)
- **Prometheus Documentation**: [https://prometheus.io/docs/](https://prometheus.io/docs/)
- **Grafana Documentation**: [https://grafana.com/docs/](https://grafana.com/docs/)
- **WebSocket Protocol**: [https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)

---

**Prepared by**: Hlex Helftd, System Architect

**Date**: 2024-10-06

---

**Note**: This System Design Document should be reviewed and updated periodically to reflect any changes in requirements or project scope. It serves as a guide for developers, stakeholders, and team members to understand the architectural decisions and their justifications.

---