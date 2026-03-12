# Logistics Microservices Platform

A containerized logistics management platform built using Node.js microservices.
The system is designed to handle core logistics operations such as authentication, client management, Orders management, Merchant management, vehicle management, invoice processing, and notifications.

The platform demonstrates microservice architecture, service isolation, and containerized deployment using Docker.

# System Overview

This platform is composed of multiple backend microservices and internal tools that work together to manage logistics workflows.
The system allows operations such as:
- User authentication and authorization
- Orders management
- Clients & Merchants management
- Vehicle management
- Invoice generation and tracking
- Pricing management
- Notifications and messaging
- Expense tracking
- Backup management
- Media management
Each component is implemented as an independent service to allow scalability and separation of responsibilities.

# Technology Stack
- Backend
 - Node.js
 - Express
 - MongoDB
 - Redis
 - TS

- Infrastructure
  - Containerized services using Docker
  - Cloud hosting on Huawei Cloud Elastic Cloud Server instances
  - Static front-end hosting served as static assets
  - Reverse proxy & routing via Nginx
  - Internal service communication over HTTP between microservices
  - Environment-based configuration for development, staging, and production

- Frontend
  - SPA built with Vuejs
  - Component-driven architecture for reusable UI elements
  - REST API integration with backend microservices
  - Environment-based configuration for multiple deployments
  - Static production build served via Nginx

# Services Overview
The full system contains 13 microservices, each responsible for a specific domain.
Main services include:

# Auth Service
Handles authentication and access control.
Responsibilities:
- user login
- JWT token generation
- token validation

# Client Service
Manages client information.
Responsibilities:
- create and update client profiles
- client search and filtering
- linking clients to Merchants and Orders
- Save every client details such as address, contact for Order

# Merchant Service
Manages merchant information.
Responsibilities:
- mananege merchant pricing
- 

rest servies goes here

# Public Demo Services
The full system contains multiple internal services.
To demonstrate the architecture and code structure, the following services are available for public review:
Auth Service
(link to repo)
Base Service
(link to repo)
These repositories represent the coding patterns and structure used across the platform.

# Demo
Short demonstration of the system running.
Example workflow:
(Video link)

# Engineering Goals
This project was built to explore and demonstrate:
- microservice architecture
- service responsibility separation
- containerized deployment
- scalable backend system design
