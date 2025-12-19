# Nginx Reverse Proxy & Load Balancer (Dockerized)

## Project Overview

This project demonstrates a **production-style Nginx setup** acting as a
**secure reverse proxy and load balancer** for multiple backend
services. The entire system is containerized using **Docker and Docker
Compose**, making it reproducible, scalable, and easy to deploy.

Nginx serves as a single entry point for all user traffic, handling
**HTTPS, load balancing, security, caching, logging, and error
handling**, while distributing requests across three backend application
instances.

------------------------------------------------------------------------

## Objectives

-   Build an Nginx reverse proxy for backend services
-   Distribute traffic using round-robin load balancing
-   Enforce HTTPS with SSL/TLS termination
-   Improve security with rate limiting
-   Improve performance using static asset caching
-   Enhance user experience with custom error pages
-   Ensure observability using access and error logs

------------------------------------------------------------------------

## Architecture Overview

    Client (Browser)
          |
          v
    +------------------+
    |      Nginx       |
    | Reverse Proxy    |
    | HTTPS + Security |
    +------------------+
          |
          v
    +---------+ +---------+ +---------+
    | Backend | | Backend | | Backend |
    |  App 1  | |  App 2  | |  App 3  |
    +---------+ +---------+ +---------+

------------------------------------------------------------------------

## Technology Stack

-   **Nginx** -- Reverse proxy & load balancer
-   **Docker** -- Containerization
-   **Docker Compose** -- Multi-container orchestration
-   **OpenSSL** -- Self-signed SSL certificates

------------------------------------------------------------------------

## Project Structure

    nginx-reverse-proxy/
    │
    ├── docker-compose.yml
    │
    ├── nginx/
    │   ├── nginx.conf
    │   ├── conf.d/
    │   │   └── app.conf
    │   ├── ssl/
    │   │   ├── cert.pem
    │   │   └── key.pem
    │   └── html/
    │       ├── 404.html
    │       └── 502.html
    │
    └── backend/
        ├── app1/
        ├── app2/
        └── app3/

------------------------------------------------------------------------

## Features Implemented

### Reverse Proxy & Load Balancing

-   Nginx routes traffic to **three backend services**
-   Uses **round-robin** algorithm by default
-   Ensures high availability

### HTTPS & Security

-   SSL/TLS termination at Nginx
-   Automatic **HTTP → HTTPS (301) redirect**
-   Self-signed SSL certificates for local development

### Rate Limiting

-   Protects backend services from excessive requests
-   Limits requests per IP
-   Excess traffic is temporarily blocked

### Performance Optimization

-   Static assets are cached using long expiry headers
-   Reduces backend load and improves response time

### Custom Error Pages

-   Friendly **404 (Not Found)** page
-   Informative **502 (Bad Gateway)** page when backend is unavailable

### Logging & Observability

-   Access logs track incoming requests
-   Error logs capture proxy and backend issues
-   Useful for debugging and monitoring

------------------------------------------------------------------------

## ▶ How to Run the Project

### 1️ Prerequisites

-   Docker installed
-   Docker Compose (v2 recommended)

### 2️ Start the services

``` bash
docker compose up --build
```

### 3️ Access the application

    https://localhost

Accept the browser SSL warning (self-signed certificate).

------------------------------------------------------------------------

## Testing & Verification

-   Refresh page to verify load balancing
-   HTTP redirects to HTTPS
-   Rapid requests trigger rate limiting
-   Stop a backend to see custom 502 page

------------------------------------------------------------------------

## Viva / Explanation Summary

> I implemented a Dockerized Nginx reverse proxy that distributes
> traffic across multiple backend services using round-robin load
> balancing. Nginx handles SSL termination, enforces HTTPS, applies rate
> limiting for security, caches static assets for performance, logs
> traffic for observability, and serves custom error pages.

------------------------------------------------------------------------

## Conclusion

This project demonstrates real-world web infrastructure concepts such as
load balancing, security hardening, performance optimization, and
containerized deployment.

**Project Status: COMPLETED (100%)**