# Project Requirements: NHS Hospital Drone Delivery System REST API

## Project Overview

Develop a robust Spring Boot REST API backend for Ngwelezane Hospital's drone-based medical delivery system. This API will serve the web portal used by nurses, pilots, and administrators to request, track, and manage emergency medical deliveries via drones in rural KwaZulu-Natal.

**Duration:** 2 Weeks (Sprint)

**Tech Stack:**
- **Backend:** Spring Boot 3.x, Java 17+
- **Database:** H2 (development), PostgreSQL (production-ready)
- **Security:** Spring Security with JWT
- **Documentation:** OpenAPI 3.0 (Swagger)
- **Testing:** JUnit 5, Mockito, TestContainers
- **Build Tool:** Maven
- **Version Control:** Git & GitHub

## Functional Requirements

### 1. User Management & Authentication

#### User Roles:
- **NURSE** - Submit medication requests, view delivery status
- **PILOT** - Access flight authorization, perform pre-flight checks, monitor drone status
- **ADMIN** - Approve/reject requests, view analytics and reports

#### Authentication Features:
- JWT-based authentication
- Role-based access control (RBAC)
- Password encryption (BCrypt)
- Session management
- Login/logout functionality

### 2. Core API Endpoints

#### Authentication Endpoints:
```
POST /api/v1/auth/login
POST /api/v1/auth/logout
POST /api/v1/auth/refresh
GET  /api/v1/auth/profile
```

#### User Management:
```
GET    /api/v1/users
GET    /api/v1/users/{id}
POST   /api/v1/users
PUT    /api/v1/users/{id}
DELETE /api/v1/users/{id}
```

#### Medication Request Management:
```
GET    /api/v1/requests
GET    /api/v1/requests/{id}
POST   /api/v1/requests
PUT    /api/v1/requests/{id}
DELETE /api/v1/requests/{id}
GET    /api/v1/requests/status/{status}
GET    /api/v1/requests/user/{userId}
```

#### Delivery Tracking:
```
GET    /api/v1/deliveries
GET    /api/v1/deliveries/{id}
PUT    /api/v1/deliveries/{id}/status
GET    /api/v1/deliveries/tracking/{trackingNumber}
GET    /api/v1/deliveries/active
```

#### Flight Management:
```
GET    /api/v1/flights
GET    /api/v1/flights/{id}
POST   /api/v1/flights
PUT    /api/v1/flights/{id}
POST   /api/v1/flights/{id}/pre-flight-check
PUT    /api/v1/flights/{id}/status
```

#### Analytics & Reporting:
```
GET    /api/v1/analytics/dashboard
GET    /api/v1/analytics/delivery-success-rate
GET    /api/v1/analytics/delivery-times
GET    /api/v1/analytics/requests-by-urgency
GET    /api/v1/analytics/pilot-performance
```

### 3. Data Models

#### User Entity:
```json
{
  "id": "Long",
  "username": "String",
  "email": "String",
  "password": "String (encrypted)",
  "role": "Enum (NURSE, PILOT, ADMIN)",
  "firstName": "String",
  "lastName": "String",
  "hospitalId": "String",
  "isActive": "Boolean",
  "createdAt": "LocalDateTime",
  "updatedAt": "LocalDateTime"
}
```

#### Medication Request Entity:
```json
{
  "id": "Long",
  "requestNumber": "String (unique)",
  "patientName": "String",
  "patientId": "String",
  "diagnosis": "String",
  "medicationRequired": "String",
  "urgencyLevel": "Enum (LOW, MEDIUM, HIGH, CRITICAL)",
  "requestedBy": "User",
  "status": "Enum (PENDING, APPROVED, REJECTED, IN_TRANSIT, DELIVERED)",
  "approvedBy": "User",
  "deliveryLocation": "String",
  "specialInstructions": "String",
  "requestedAt": "LocalDateTime",
  "approvedAt": "LocalDateTime",
  "estimatedDeliveryTime": "LocalDateTime"
}
```

#### Delivery Entity:
```json
{
  "id": "Long",
  "trackingNumber": "String (unique)",
  "request": "MedicationRequest",
  "flight": "Flight",
  "status": "Enum (PREPARING, IN_TRANSIT, DELIVERED, FAILED)",
  "currentLocation": "String",
  "estimatedArrival": "LocalDateTime",
  "actualDeliveryTime": "LocalDateTime",
  "deliveryNotes": "String"
}
```

#### Flight Entity:
```json
{
  "id": "Long",
  "flightNumber": "String (unique)",
  "pilot": "User",
  "droneId": "String",
  "status": "Enum (SCHEDULED, PRE_FLIGHT, IN_FLIGHT, COMPLETED, CANCELLED)",
  "departureLocation": "String",
  "destinationLocation": "String",
  "preFlightCheckCompleted": "Boolean",
  "weatherConditions": "String",
  "scheduledDeparture": "LocalDateTime",
  "actualDeparture": "LocalDateTime",
  "estimatedArrival": "LocalDateTime",
  "actualArrival": "LocalDateTime"
}
```

### 4. Business Logic Requirements

#### Request Workflow:
1. Nurse submits medication request
2. System validates request data
3. Request enters PENDING status
4. Admin reviews and approves/rejects
5. Approved requests automatically create delivery and flight records
6. Pilot performs pre-flight checks
7. System tracks delivery progress
8. Delivery completion updates all related records

#### Validation Rules:
- Emergency requests (CRITICAL urgency) auto-approved for specific medications
- Pilot can only be assigned one active flight at a time
- Delivery location must be within 50km radius of hospital
- Pre-flight checks mandatory before flight departure

## Technical Requirements

### 1. Spring Boot Configuration

#### Dependencies:
```xml
- spring-boot-starter-web
- spring-boot-starter-data-jpa
- spring-boot-starter-security
- spring-boot-starter-validation
- spring-boot-starter-test
- springdoc-openapi-starter-webmvc-ui
- jjwt-api, jjwt-impl, jjwt-jackson
- h2database (dev), postgresql (prod)
- lombok
- mapstruct
```

#### Application Properties:
- JWT secret configuration
- Database connection settings
- CORS configuration for frontend integration
- Logging levels
- API rate limiting

### 2. Security Implementation

#### JWT Configuration:
- Token expiration: 24 hours
- Refresh token: 7 days
- Secure HTTP-only cookies for production
- Role-based method security

#### CORS Policy:
- Allow frontend origins (localhost:3000, production domain)
- Permitted headers: Authorization, Content-Type
- Allowed methods: GET, POST, PUT, DELETE

### 3. Database Schema

#### Key Tables:
- users
- medication_requests
- deliveries
- flights
- pre_flight_checks
- delivery_locations
- audit_logs

#### Relationships:
- User 1:N MedicationRequest (as requester)
- User 1:N MedicationRequest (as approver)
- User 1:N Flight (as pilot)
- MedicationRequest 1:1 Delivery
- Flight 1:N Delivery
- Flight 1:1 PreFlightCheck

### 4. Exception Handling

#### Custom Exceptions:
- ResourceNotFoundException
- UnauthorizedAccessException
- InvalidRequestException
- BusinessRuleViolationException
- ExternalServiceException

#### Global Error Responses:
```json
{
  "timestamp": "ISO-8601",
  "status": "HTTP_STATUS_CODE",
  "error": "ERROR_TYPE",
  "message": "Human readable message",
  "path": "API_ENDPOINT",
  "requestId": "UUID"
}
```

## Deliverables

### Week 1:
- [ ] Project setup and configuration
- [ ] Database schema design and implementation
- [ ] User management and authentication APIs
- [ ] Medication request CRUD operations
- [ ] Basic security implementation
- [ ] Unit tests for core functionality

### Week 2:
- [ ] Delivery tracking APIs
- [ ] Flight management endpoints
- [ ] Analytics and reporting features
- [ ] Integration tests
- [ ] API documentation (Swagger)
- [ ] Docker containerization
- [ ] Production-ready configurations

## API Documentation

### Swagger/OpenAPI 3.0:
- Interactive API documentation at `/swagger-ui.html`
- JSON specification at `/v3/api-docs`
- Comprehensive endpoint descriptions
- Request/response examples
- Authentication requirements per endpoint

### Response Standards:
```json
// Success Response
{
  "success": true,
  "data": {},
  "message": "Operation completed successfully",
  "timestamp": "2025-08-03T10:00:00Z"
}

// Error Response
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": ["Field 'email' is required"]
  },
  "timestamp": "2025-08-03T10:00:00Z"
}
```

## Testing Strategy

### Unit Testing (70% coverage minimum):
- Service layer business logic
- Repository operations
- Utility functions
- Validation logic

### Integration Testing:
- API endpoint testing
- Database integration
- Security configuration
- External service mocking

### Test Scenarios:
- Authentication flows
- Role-based access control
- Request approval workflow
- Delivery tracking updates
- Error handling paths

## Performance Requirements

### Response Times:
- Authentication: < 200ms
- CRUD operations: < 500ms
- Analytics queries: < 2s
- File uploads: < 5s

### Scalability:
- Support 100 concurrent users
- Handle 1000 requests/hour
- Database connection pooling
- Caching for frequent queries

## Security Considerations

### Data Protection:
- Input validation and sanitization
- SQL injection prevention
- XSS protection
- CSRF protection with tokens
- Sensitive data encryption

### Audit Logging:
- User actions tracking
- Request approval history
- System access logs
- Error incident logging

## Deployment & Environment

### Development Environment:
- H2 in-memory database
- Relaxed CORS policy
- Debug logging enabled
- Hot reload configuration

### Production Considerations:
- PostgreSQL database
- Environment-specific configurations
- Health check endpoints
- Monitoring and alerting integration
- Log aggregation setup

## Success Metrics

### Technical Metrics:
- API response time < 500ms for 95% of requests
- 99.9% uptime during business hours
- Zero critical security vulnerabilities
- 80%+ test coverage

### Business Metrics:
- Successful request processing rate > 95%
- Average delivery approval time < 30 minutes
- System availability during emergency situations
- User satisfaction with API performance

## Integration Points

### Frontend Integration:
- RESTful API consumption
- WebSocket support for real-time updates (bonus)
- File upload capabilities for documentation
- Pagination and filtering support

### External Services (Mock for MVP):
- Weather API integration
- GPS tracking service
- SMS/Email notification service
- Hospital management system

## File Structure

```
nhs-backend/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/nhs/dronedelivery/
│   │   │       ├── NhsDroneDeliveryApplication.java
│   │   │       ├── config/
│   │   │       │   ├── SecurityConfig.java
│   │   │       │   ├── JwtConfig.java
│   │   │       │   └── OpenApiConfig.java
│   │   │       ├── controller/
│   │   │       │   ├── AuthController.java
│   │   │       │   ├── UserController.java
│   │   │       │   ├── RequestController.java
│   │   │       │   ├── DeliveryController.java
│   │   │       │   ├── FlightController.java
│   │   │       │   └── AnalyticsController.java
│   │   │       ├── service/
│   │   │       │   ├── AuthService.java
│   │   │       │   ├── UserService.java
│   │   │       │   ├── RequestService.java
│   │   │       │   ├── DeliveryService.java
│   │   │       │   ├── FlightService.java
│   │   │       │   └── AnalyticsService.java
│   │   │       ├── repository/
│   │   │       │   ├── UserRepository.java
│   │   │       │   ├── RequestRepository.java
│   │   │       │   ├── DeliveryRepository.java
│   │   │       │   └── FlightRepository.java
│   │   │       ├── entity/
│   │   │       │   ├── User.java
│   │   │       │   ├── MedicationRequest.java
│   │   │       │   ├── Delivery.java
│   │   │       │   └── Flight.java
│   │   │       ├── dto/
│   │   │       │   ├── request/
│   │   │       │   ├── response/
│   │   │       │   └── mapper/
│   │   │       ├── exception/
│   │   │       │   ├── GlobalExceptionHandler.java
│   │   │       │   └── custom/
│   │   │       └── util/
│   │   └── resources/
│   │       ├── application.yml
│   │       ├── application-dev.yml
│   │       ├── application-prod.yml
│   │       └── data.sql
│   └── test/
│       └── java/
│           └── com/nhs/dronedelivery/
│               ├── controller/
│               ├── service/
│               ├── repository/
│               └── integration/
├── docker/
│   ├── Dockerfile
│   └── docker-compose.yml
├── docs/
│   ├── api-docs.md
│   └── deployment-guide.md
├── pom.xml
└── README.md
```

## Next Steps

1. **Project Initialization**: Set up Spring Boot project with required dependencies
2. **Database Design**: Create entity models and repository interfaces
3. **Security Setup**: Implement JWT authentication and role-based authorization
4. **API Development**: Build REST endpoints following OpenAPI specifications
5. **Testing Implementation**: Write comprehensive unit and integration tests
6. **Documentation**: Complete API documentation and deployment guides
7. **Frontend Integration**: Ensure seamless integration with the web portal

This backend API will provide a solid foundation for the NHS Hospital Drone Delivery System, enabling efficient medical supply delivery management while maintaining high security and performance standards suitable for critical healthcare operations.
