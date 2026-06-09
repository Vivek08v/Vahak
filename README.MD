# Vahak - Distributed Ride Hailing Platform

## Overview

Vahak is a distributed ride-hailing platform inspired by systems such as Uber and Ola. The project focuses on solving real-world backend challenges including driver discovery, real-time communication, distributed booking assignment, concurrency control, event-driven communication, and geospatial search.

The system is built using a microservices architecture where each service owns a specific business responsibility and communicates asynchronously through Kafka.

---

## Problem Statement

When a customer requests a ride, the platform must:

* Find nearby available drivers in real time.
* Prevent the same driver from receiving multiple bookings simultaneously.
* Handle concurrent driver acceptance requests.
* Ensure only one driver is assigned to a booking.
* Notify drivers and customers instantly about booking updates.
* Scale independently across services.

The project explores how production-grade ride-hailing systems address these challenges.

---

## System Architecture

### Services

#### Booking Service

Responsible for the booking lifecycle.

Responsibilities:

* Create bookings
* Maintain booking state
* Handle driver acceptance events
* Perform winner selection
* Prevent duplicate assignments using distributed locking
* Publish booking assignment events

#### Location Service

Responsible for geospatial operations.

Responsibilities:

* Track driver locations
* Store driver coordinates in Redis GEO indexes
* Find nearby drivers
* Reserve drivers during booking allocation
* Release reservations after booking completion

#### Socket Service

Responsible for real-time communication.

Responsibilities:

* Maintain WebSocket connections
* Notify customers and drivers
* Deliver booking requests
* Deliver booking assignment updates

---

## Tech Stack

Backend:

* Java
* Spring Boot
* Spring Data JPA
* Spring WebSocket

Messaging:

* Apache Kafka

Caching & Geospatial Search:

* Redis
* Redis GEO commands

Database:

* MySQL

Infrastructure:

* Docker
* Docker Compose

---

## Booking Flow

### Step 1: Booking Creation

Customer creates a booking request.

Booking Service publishes a booking-created event.

### Step 2: Driver Discovery

Location Service consumes the event and performs a Redis GEO search to find nearby drivers.

Eligible drivers are temporarily reserved to prevent duplicate allocation.

### Step 3: Driver Notification

Location Service publishes candidate driver information.

Socket Service sends booking requests to all candidate drivers.

### Step 4: Driver Acceptance

Drivers can accept or reject the booking.

Acceptance events are sent through Kafka to Booking Service.

### Step 5: Winner Selection

Booking Service uses a distributed lock based on bookingId.

Only the first valid acceptance succeeds.

Late acceptance requests are rejected.

### Step 6: Assignment Event

Booking Service publishes a BookingAssignedEvent.

Consumers:

* Location Service (release reservations)
* Socket Service (notify drivers and customers)

---

## Concurrency Handling

One of the core challenges of ride-hailing systems is preventing multiple drivers from being assigned to the same booking.

Example:

Driver A accepts
Driver B accepts
Driver C accepts

All within milliseconds.

To solve this:

* Booking-level distributed locking is used.
* Booking state is stored in Redis.
* Assignment status is validated inside the critical section.
* Only one acceptance can transition a booking from PENDING to ASSIGNED.

This guarantees a single winner even under concurrent requests.

---

## Redis Usage

### Geospatial Search

Redis GEO indexes are used for:

* Driver location tracking
* Nearby driver discovery

### Reservation Management

Temporary reservations prevent a driver from being considered for multiple bookings simultaneously.

### Booking State

Redis stores transient booking state for low-latency winner selection.

---

## Kafka Event-Driven Communication

The platform uses Kafka for asynchronous communication between services.

Benefits:

* Loose coupling
* Independent scaling
* Improved fault isolation
* Event replay capability

Example Events:

* BookingCreatedEvent
* DriverAcceptedEvent
* BookingAssignedEvent
* DriverReservationReleasedEvent

---

## Key Engineering Challenges Solved

### Real-Time Driver Discovery

Implemented Redis GEO queries to locate nearby drivers efficiently.

### Duplicate Driver Prevention

Introduced temporary reservation mechanisms to avoid allocating the same driver to multiple customers.

### Distributed Winner Selection

Handled concurrent driver acceptance using booking-level locking.

### Event-Driven Architecture

Decoupled services using Kafka producers and consumers.

### Real-Time Notifications

Implemented WebSocket-based communication for low-latency updates.

---

## Future Improvements

* Dynamic surge pricing
* Route optimization
* Driver ranking system
* Retry-based driver allocation strategy
* Dead-letter queues
* Observability with Prometheus and Grafana
* Kubernetes deployment

---

## Learning Outcomes

This project helped explore:

* Microservice design
* Distributed systems
* Event-driven architecture
* Redis GEO indexing
* Kafka messaging
* Concurrency control
* WebSocket communication
* Scalability patterns used in ride-hailing platforms
