# User Service

Spring Boot REST API using MongoDB with DTOs, validation, global exception handling, logging, and Micrometer tracing.

## Tech Stack

- Java 17
- Spring Boot 3.5.6
- Spring Web
- Spring Data MongoDB
- Spring Validation
- Spring Boot Actuator
- Micrometer Tracing + Brave
- Lombok

## Project Structure

```text
src/main/java/com/example/userservice
├── UserServiceApplication.java
├── config/MongoAuditingConfig.java
├── controller/UserController.java
├── dto/CreateUserRequest.java
├── dto/UpdateUserRequest.java
├── dto/UserResponse.java
├── dto/ErrorResponse.java
├── exception/DuplicateUserException.java
├── exception/GlobalExceptionHandler.java
├── exception/UserNotFoundException.java
├── mapper/UserMapper.java
├── model/User.java
├── repository/UserRepository.java
└── service/UserService.java
```

## Prerequisites

- Java 17+
- Maven 3.9+
- MongoDB running locally on `mongodb://localhost:27017/userdb`

## Run MongoDB with Docker

```bash
docker run --name local-mongo -p 27017:27017 -d mongo:latest
```

## Run the App

```bash
mvn clean spring-boot:run
```

Base URL:

```text
http://localhost:8080/api/v1/users
```

## APIs

### Create User

```bash
curl -X POST http://localhost:8080/api/v1/users \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "Anil",
    "lastName": "Morrisetti",
    "email": "anil@test.com",
    "phone": "1234567890"
  }'
```

### Get All Users

```bash
curl http://localhost:8080/api/v1/users
```

### Get User by ID

```bash
curl http://localhost:8080/api/v1/users/{id}
```

### Update User

```bash
curl -X PUT http://localhost:8080/api/v1/users/{id} \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "Anil Kumar",
    "phone": "9876543210"
  }'
```

### Delete User

```bash
curl -X DELETE http://localhost:8080/api/v1/users/{id}
```

## Actuator

```bash
curl http://localhost:8080/actuator/health
curl http://localhost:8080/actuator/metrics
```

## Logging and Tracing

The app includes trace/span IDs in logs using this pattern:

```properties
logging.pattern.level=%5p [${spring.application.name:},%X{traceId:-},%X{spanId:-}]
```

To view traces in Zipkin locally:

```bash
docker run -d -p 9411:9411 openzipkin/zipkin
```

Then open Zipkin UI:

```text
http://localhost:9411
```

## Notes

- Enable annotation processing in your IDE for Lombok.
- `@EnableMongoAuditing` is configured to populate `createdAt` and `updatedAt`.
