# FlexAI Cloud Platform

This directory contains the infrastructure and code for the FlexAI SaaS platform.

## Architecture

The platform is designed to run on a single powerful VM (vertical scaling) or a cluster, using Docker Compose for orchestration.

### Components

1.  **Traefik**: Reverse proxy and load balancer. It handles SSL termination (Let's Encrypt) and routes traffic to the correct container based on the subdomain (`customer.aiflex.dev`).
2.  **Management App**: A web application (Next.js/Node.js) where users sign up, pay (Stripe), and manage their instances.
3.  **FlexAI Instances**: Isolated Docker containers for each customer.

## Directory Structure

- `traefik/`: Traefik configuration.
- `management/`: The SaaS management application code.
- `instances/`: Directory where customer data volumes are stored.

## Getting Started

1.  **DNS Setup**: Point `*.aiflex.dev` to the VM's IP address.
2.  **Environment Variables**: Copy `.env.example` to `.env` and fill in the secrets.
3.  **Start Infrastructure**:
    ```bash
    docker-compose up -d
    ```
