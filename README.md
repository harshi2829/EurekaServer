# Eureka Server

This is the service registry for my Banking System project. Every microservice registers itself here when it starts up, so services can find each other by name instead of hardcoded IPs.

Think of it like a contact list. When Account Service needs to talk to Auth Service, it asks Eureka for the address instead of having it hardcoded somewhere.

## Tech Stack

- Java 17
- Spring Boot 3
- Spring Cloud Netflix Eureka Server

## Port

8761

## How to Run (with Docker)

This service is part of a larger Docker setup. Clone the main repo and follow the instructions there:
https://github.com/harshi2829/Banking-microservices-docker

## How to Run (standalone)

./mvnw spring-boot:run

Then open http://localhost:8761 to see the dashboard.

## Part of

Banking Microservices project: https://github.com/harshi2829/Banking-microservices-docker
