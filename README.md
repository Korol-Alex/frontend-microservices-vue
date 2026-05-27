# Frontend Microservices Vue.js Project

Four independent Vue.js SPAs built as part of a hybrid microservice deployment at SoftServe Academy. Each service runs on a dedicated port and is deployed to Kubernetes via Helm charts.

## Architecture Decisions

**JWT Cross-Service Authentication**
Each service runs on a separate port (5100–5400), which means standard 
cookie-based auth doesn't work across origins. Solution: JWT tokens stored 
in Pinia store, propagated between services on each navigation via shared 
localStorage key with a structured access pattern.

**Why separate SPAs vs one monolith**
Each page deploys and scales independently. Allows targeted Helm rollouts 
per service without redeploying the entire frontend.

## Technical Setup and Local Development

### Prerequisites

Ensure you have the following installed:

- Node.js: v18.x or higher
- npm: v9.x or higher

### Project Structure

Frontend services are located in the `services/` directory, each running on a dedicated port:

- **Login Service** (`login_front`)
  - Port: 5100
  - Description: Handles user authentication and authorization.
- **Map Service** (`map_front`)
  - Port: 5200
  - Description: Provides the main map interface for data visualization.
- **Admin Service** (`admin_front`)
  - Port: 5300
  - Description: Centralized administration and management panel.
- **Voting Service** (`voting_front`)
  - Port: 5400
  - Description: Manages user voting and polling functionalities.

### Installation and Running Locally

1. **Environment Variables**:

    `map_front` requires `VITE_MAPBOX_TOKEN` injected at runtime (not baked 
    into the image). See `services/map_front/entrypoint.sh` for the injection 
    pattern using a `.env.map.front` file

2. **Service Installation**:

    Navigate into each service directory and install dependencies:

    ```bash
    cd services/<service_name>_front
    npm install
    ```

3. **Local Development Server**:

    To start a development server for a specific service:

    ```bash
    npm run dev
    ```

## Notes

- Each microservice operates independently.
- JWT authentication is shared across all services — see Architecture Decisions above.
- For full application functionality, ensure all necessary services are running concurrently.

## Deployment

Each service is containerized with a multi-stage Dockerfile and deployed 
to Kubernetes (EKS) via individual Helm charts. Part of a larger hybrid 
infrastructure (EC2 + EKS) provisioned with Terraform.