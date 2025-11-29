# FTGO Microservices - UML Diagrams Index

## Project Overview

**FTGO** (Food Delivery Go) is a comprehensive example application demonstrating microservice patterns and architecture. It's built with:
- **Spring Boot** microservices
- **Kafka** for event-driven messaging
- **Eventuate Tram** for transactional messaging
- **JPA/Hibernate** for data persistence
- **MySQL** for relational data storage
- **Elasticsearch** for search capabilities
- **Docker & Kubernetes** for deployment

## Generated UML Diagrams

### 1. System Architecture Diagrams

#### 01-architecture.puml
**High-level system architecture** showing all microservices, API Gateway, message bus, and data storage.
- **Components**: 8 microservices, API Gateway, Kafka, MySQL, Elasticsearch
- **Relationships**: HTTP/REST communication, event publishing/consumption
- **Use Case**: Understanding the overall system structure

```
┌─────────────────────────────────────────────────────────────┐
│                    API Gateway                              │
└─────────────────────────────────────────────────────────────┘
                          ↓ HTTP/REST
        ┌──────────────────┼──────────────────┐
        ↓                  ↓                   ↓
    Order Service      Consumer Service   Restaurant Service
        │                  │                   │
        └──────────────────┼───────────────────┘
                          ↓
                    Apache Kafka (Events)
        ┌──────────────────┼──────────────────┐
        ↓                  ↓                   ↓
    Kitchen Service   Delivery Service   Accounting Service
        │                  │                   │
        └──────────────────┴───────────────────┘
                          ↓
                  Order History Service
```

### 2. Domain Model Diagrams

#### 02-order-service-domain.puml
**Order Service domain model** including Order aggregate, LineItem, OrderState, and related repositories.
- **Classes**: Order, LineItem, OrderState (enum), Address
- **Relationships**: Composition, Enumeration
- **Patterns**: Domain-Driven Design (DDD), Aggregate Pattern

#### 03-consumer-service-domain.puml
**Consumer Service domain model** with Consumer aggregate and address management.
- **Classes**: Consumer, Address, AddressType (enum)
- **Relationships**: One-to-Many (Consumer to Address)
- **Patterns**: Value Objects, Aggregate

#### 04-restaurant-service-domain.puml
**Restaurant Service domain model** with Restaurant, Menu, and MenuItem.
- **Classes**: Restaurant, Menu, MenuItem, RestaurantStatus (enum)
- **Relationships**: Menu composition, MenuItem collection
- **Patterns**: Menu management, Inventory patterns

### 3. Service Architecture Diagrams

#### 05-api-gateway.puml
**API Gateway architecture** showing request/response flow, authentication, rate limiting.
- **Components**: ApiGatewayController, AuthenticationFilter, RateLimiter, RequestRouter
- **Proxies**: OrderServiceProxy, ConsumerServiceProxy, RestaurantServiceProxy
- **Pattern**: API Gateway pattern for request routing

#### 06-event-driven-architecture.puml
**Event-driven microservices architecture** demonstrating pub/sub pattern.
- **Event Sources**: Order, Consumer, Restaurant Services
- **Event Consumers**: Kitchen, Delivery, Accounting, Order History Services
- **Broker**: Apache Kafka
- **Patterns**: Event sourcing, CQRS, Saga orchestration

#### 07-order-creation-sequence.puml
**Order creation sequence diagram** showing the flow from API to multiple services.
- **Sequence**: Client → Gateway → Order Service → Kafka → Multiple Services
- **Async Messaging**: Event-driven interactions
- **Pattern**: Choreography-based saga

### 4. Dependency and Structure Diagrams

#### 08-service-dependencies.puml
**Service dependency graph** showing how services depend on shared libraries and frameworks.
- **Shared Libraries**: FTGO Common, FTGO Common JPA, FTGO Test Util
- **Frameworks**: Spring Boot, Spring Data JPA, Eventuate
- **Technologies**: Kafka, MySQL, Elasticsearch

#### 09-package-structure.puml
**Package structure** of the entire application showing typical microservice package layout.
- **Standard Packages**: domain, messaging, web, service, saga
- **Organization**: Follows layered architecture pattern
- **Consistency**: All services follow similar structure

#### 10-component-interaction.puml
**Component interaction pattern** showing how requests flow through a typical service.
- **Flow**: Client → Controller → Service → Repository → Database
- **Events**: Service publishing events to Kafka
- **Pattern**: Layered architecture with event publication

### 5. Service-Specific Class Diagrams

#### 09-ftgo-order-service-classes.puml
Detailed class hierarchy of the Order Service implementation.

#### 09-ftgo-consumer-service-classes.puml
Detailed class hierarchy of the Consumer Service implementation.

#### 09-ftgo-restaurant-service-classes.puml
Detailed class hierarchy of the Restaurant Service implementation.

#### 09-ftgo-kitchen-service-classes.puml
Detailed class hierarchy of the Kitchen Service implementation.

#### 09-ftgo-delivery-service-classes.puml
Detailed class hierarchy of the Delivery Service implementation.

#### 09-ftgo-accounting-service-classes.puml
Detailed class hierarchy of the Accounting Service implementation.

#### 09-ftgo-order-history-service-classes.puml
Detailed class hierarchy of the Order History Service (CQRS view).

#### 09-ftgo-api-gateway-classes.puml
Detailed class hierarchy of the API Gateway implementation.

## Key Microservices

### 1. Order Service
- **Responsibility**: Order creation, management, and state transitions
- **Events Published**: OrderCreated, OrderApproved, OrderConfirmed, OrderPreparing
- **Events Consumed**: From Restaurant, Kitchen, Delivery services
- **Pattern**: Saga orchestrator for complex order workflows

### 2. Consumer Service
- **Responsibility**: Consumer profile, address management, verification
- **Events Published**: ConsumerCreated, ConsumerVerified
- **Storage**: MySQL database
- **API**: REST endpoints for consumer operations

### 3. Restaurant Service
- **Responsibility**: Restaurant catalog, menu management
- **Events Published**: RestaurantCreated, MenuUpdated
- **Operations**: Validates order items against menu

### 4. Kitchen Service
- **Responsibility**: Kitchen ticket management, preparation
- **Events Consumed**: OrderApproved, OrderConfirmed
- **Events Published**: TicketCreated, TicketPreparing, TicketReady

### 5. Delivery Service
- **Responsibility**: Delivery logistics, tracking
- **Events Consumed**: OrderReady, OrderPickedUp
- **Events Published**: DeliveryScheduled, DeliveryPickedUp, DeliveryDelivered

### 6. Accounting Service
- **Responsibility**: Payment processing, financial transactions
- **Events Published**: PaymentAuthorized, PaymentFailed
- **Saga Pattern**: Participates in Order Creation Saga
- **Payment Processing**: Transactional consistency

### 7. Order History Service
- **Responsibility**: Read-only order history view (CQRS pattern)
- **Technology**: Elasticsearch for search
- **Events Consumed**: All events for materialized view
- **Pattern**: CQRS Query Side

### 8. API Gateway
- **Responsibility**: Entry point for all clients
- **Features**: Authentication, rate limiting, request routing
- **Proxy Pattern**: Routes to appropriate microservices
- **Response Transformation**: Unifies response formats

## Key Architectural Patterns

### 1. **Microservices Pattern**
- Each service is independently deployable
- Services communicate via HTTP/REST and async messaging
- Database per service principle

### 2. **Event-Driven Architecture**
- Services publish domain events to Kafka
- Other services consume events asynchronously
- Enables loose coupling between services

### 3. **Saga Pattern**
- Distributed transactions across services
- Choreography-based saga for order creation
- Handles compensating transactions on failures

### 4. **API Gateway Pattern**
- Single entry point for all clients
- Handles cross-cutting concerns (auth, rate limiting)
- Routes requests to appropriate services

### 5. **CQRS (Command Query Responsibility Segregation)**
- Order Service handles commands (creates, updates orders)
- Order History Service provides queries (read-only view)
- Separate models for command and query

### 6. **Domain-Driven Design (DDD)**
- Each service has well-defined domain boundaries
- Aggregate roots manage domain logic
- Domain events published for state changes

## Technology Stack

| Component | Technology |
|-----------|-----------|
| Framework | Spring Boot 2.x |
| Build | Gradle |
| Data Access | Spring Data JPA, Hibernate |
| Messaging | Kafka, Eventuate Tram |
| Database | MySQL |
| Search | Elasticsearch |
| Serialization | Jackson, Protocol Buffers |
| Testing | JUnit, Testcontainers |
| Deployment | Docker, Kubernetes |
| API Documentation | Swagger/OpenAPI |

## How to View the Diagrams

### Option 1: PlantUML Preview in VS Code
1. Install PlantUML Preview extension
2. Open any `.puml` file
3. Press `Alt+D` or right-click and select "Preview PlantUML"

### Option 2: Online PlantUML Viewer
1. Go to http://www.plantuml.com/plantuml/uml/
2. Copy-paste the content from any `.puml` file
3. View the diagram

### Option 3: Generate PNG/SVG
```bash
# Install PlantUML (requires Java)
sudo apt-get install plantuml

# Generate PNG
plantuml *.puml

# Generate SVG
plantuml -tsvg *.puml
```

## Project Structure

```
ftgo-application/
├── ftgo-order-service/              # Order microservice
├── ftgo-consumer-service/           # Consumer microservice
├── ftgo-restaurant-service/         # Restaurant microservice
├── ftgo-kitchen-service/            # Kitchen microservice
├── ftgo-delivery-service/           # Delivery microservice
├── ftgo-accounting-service/         # Accounting microservice
├── ftgo-order-history-service/      # Order history (CQRS view)
├── ftgo-api-gateway/                # API Gateway
├── ftgo-common/                     # Shared libraries
├── ftgo-common-jpa/                 # JPA utilities
├── ftgo-test-util/                  # Testing utilities
├── docker-compose.yml               # Docker Compose setup
├── build.gradle                     # Gradle build file
├── settings.gradle                  # Gradle settings
└── uml-diagrams/                    # Generated UML diagrams (this directory)
```

## Building and Running

### Build the Project
```bash
cd ftgo-application
./gradlew build -x test
```

### Run with Docker Compose
```bash
docker-compose up
```

### Access Services
- API Gateway: http://localhost:8080
- Order Service Swagger: http://localhost:8001/swagger-ui.html
- Consumer Service Swagger: http://localhost:8002/swagger-ui.html
- Restaurant Service Swagger: http://localhost:8003/swagger-ui.html
- Kitchen Service Swagger: http://localhost:8004/swagger-ui.html
- Accounting Service Swagger: http://localhost:8005/swagger-ui.html

## Learning Resources

### From the Generated Diagrams
1. **Architecture Overview**: Start with `01-architecture.puml`
2. **Service Interactions**: Review `06-event-driven-architecture.puml`
3. **Domain Models**: Study service-specific domain diagrams
4. **Implementation Details**: Examine service-specific class diagrams

### Understanding the Code
- Each service follows standard Spring Boot microservice pattern
- Look for `@Service`, `@Repository`, `@Controller` annotations
- Event listeners are typically in `messaging` package
- Domain logic is in `domain` package

### Key Design Principles
1. **Bounded Contexts**: Each service has clear boundaries
2. **Aggregate Roots**: Root entities manage domain consistency
3. **Event Sourcing**: Immutable event records maintain history
4. **Transactional Messaging**: Eventuate Tram ensures consistency
5. **Saga Pattern**: Distributed transactions without distributed locks

## Next Steps

1. **Customize Diagrams**: Edit `.puml` files to add more details
2. **Generate Documentation**: Use PlantUML to create documentation
3. **Extend Models**: Add new services following established patterns
4. **Performance Analysis**: Use diagrams to identify optimization opportunities
5. **Team Training**: Use diagrams for architecture discussions

---

**Generated**: November 29, 2025
**Project**: FTGO - Food Delivery Microservices Example
**Source**: https://github.com/microservices-patterns/ftgo-application
