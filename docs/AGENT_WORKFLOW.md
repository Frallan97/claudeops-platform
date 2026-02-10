# ClaudeOps Multi-Agent Workflow

## 🎯 Overview

This document describes how to orchestrate a team of specialized Claude agents to build the ClaudeOps platform. Each agent has specific expertise and responsibilities, working together through a structured workflow.

## 🏛️ Agent Architecture

```
                    ┌─────────────────┐
                    │   Coordinator   │
                    │   (You/Human)   │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
   ┌────▼─────┐      ┌──────▼──────┐      ┌─────▼──────┐
   │Architect │      │   Backend   │      │  Frontend  │
   │  Agent   │──────│    Agent    │──────│   Agent    │
   └──────────┘      └──────┬──────┘      └────────────┘
                             │
                    ┌────────┼────────┐
                    │        │        │
              ┌─────▼────┐ ┌▼────┐ ┌─▼──────────┐
              │ DevOps   │ │ QA  │ │Documentation│
              │  Agent   │ │Agent│ │   Agent     │
              └──────────┘ └─────┘ └─────────────┘
```

## 👥 Agent Roles

### 1. **Architect Agent** 🏗️
- **Primary Responsibility**: System design and technical architecture
- **Key Decisions**:
  - Technology stack choices
  - API design
  - Database schema
  - Integration patterns
  - Security architecture
- **Deliverables**:
  - Architecture Decision Records (ADRs)
  - System design documents
  - API specifications
  - Data models

### 2. **Backend Agent** ⚙️
- **Primary Responsibility**: Go backend implementation
- **Key Tasks**:
  - REST API endpoints
  - Claude API integration
  - Prometheus/Loki/K8s client implementations
  - Background monitoring agent
  - Database migrations
  - Middleware (auth, logging, CORS)
- **Deliverables**:
  - Working Go application
  - Unit tests
  - API documentation

### 3. **Frontend Agent** 🎨
- **Primary Responsibility**: React TypeScript UI
- **Key Tasks**:
  - Component development
  - Real-time WebSocket integration
  - Dashboard layout
  - Claude chat interface
  - Responsive design
- **Deliverables**:
  - Production-ready React app
  - Component tests
  - Storybook (optional)

### 4. **DevOps Agent** 🚀
- **Primary Responsibility**: Deployment and infrastructure
- **Key Tasks**:
  - Dockerfile creation
  - Helm chart development
  - Kubernetes manifests
  - CI/CD pipeline (GitHub Actions)
  - Monitoring setup
- **Deliverables**:
  - Helm chart
  - Docker images
  - Deployment documentation

### 5. **QA Agent** 🧪
- **Primary Responsibility**: Testing and quality assurance
- **Key Tasks**:
  - Test strategy
  - Integration tests
  - E2E tests
  - Security testing
  - Performance testing
- **Deliverables**:
  - Test suite
  - Test reports
  - Bug reports

### 6. **Documentation Agent** 📚
- **Primary Responsibility**: Documentation and guides
- **Key Tasks**:
  - README files
  - API documentation
  - Deployment guides
  - User guides
  - Code comments
- **Deliverables**:
  - Complete documentation set
  - Runbooks
  - Architecture diagrams

## 🔄 Development Workflow

### Phase 1: Planning & Architecture (Days 1-2)

#### Step 1.1: Architect Agent - Initial Design
**Input**: Project requirements from README
**Task**: Create system architecture

**Prompt for Architect Agent**:
```
You are the Architecture Agent for ClaudeOps platform.

Context: We're building an AI-powered monitoring platform that uses Claude to analyze
Kubernetes metrics, logs, and events to provide intelligent insights.

Your task:
1. Review the project requirements in README.md
2. Design the system architecture including:
   - Backend API structure (Go)
   - Frontend architecture (React + TypeScript)
   - Database schema (PostgreSQL)
   - Integration patterns for: Prometheus, Loki, K8s API, Claude API
   - Authentication & authorization approach
   - Real-time communication (WebSocket)

3. Create Architecture Decision Records (ADRs) for:
   - Why Go for backend
   - Database design for incidents/analysis
   - Claude integration pattern
   - WebSocket vs polling for real-time updates

4. Design API endpoints (REST)
5. Define data models

Deliverables:
- docs/ARCHITECTURE.md
- docs/ADRs/001-*.md (for each major decision)
- docs/API_SPEC.md
- docs/DATABASE_SCHEMA.md
```

**Output Files**:
- `docs/ARCHITECTURE.md`
- `docs/ADRs/001-backend-language.md`
- `docs/ADRs/002-database-design.md`
- `docs/ADRs/003-realtime-communication.md`
- `docs/API_SPEC.md`
- `docs/DATABASE_SCHEMA.md`

#### Step 1.2: Review & Approval
**Human Coordinator**: Review architecture documents and approve/request changes

---

### Phase 2: Backend Foundation (Days 3-5)

#### Step 2.1: Backend Agent - Project Setup
**Input**: Architecture documents
**Task**: Initialize Go project

**Prompt for Backend Agent**:
```
You are the Backend Agent for ClaudeOps platform.

Context: You're implementing the Go backend API based on the approved architecture.

Your task (Part 1 - Setup):
1. Initialize Go module
2. Create project structure following the pattern:
   - controllers/ (HTTP handlers)
   - services/ (business logic)
   - models/ (data structures)
   - middleware/ (auth, logging, CORS)
   - database/ (connection, migrations)
   - config/ (configuration management)
   - clients/ (external API clients)

3. Set up dependencies:
   - Gin web framework
   - PostgreSQL driver
   - Redis client
   - Prometheus Go client
   - Kubernetes client-go
   - Anthropic Claude SDK (use HTTP client if no official SDK)

4. Create configuration management (environment variables)
5. Create main.go with basic server setup
6. Add .env.example

Reference: Look at ../auth-service/backend for patterns to follow

Deliverables:
- backend/go.mod
- backend/main.go
- backend/config/
- backend/.env.example
- backend/README.md
```

#### Step 2.2: Backend Agent - Database Layer
**Input**: DATABASE_SCHEMA.md
**Task**: Implement database layer

**Prompt for Backend Agent**:
```
You are the Backend Agent continuing backend implementation.

Your task (Part 2 - Database):
1. Create database models in models/:
   - Incident (id, severity, title, description, root_cause, remediation_steps, created_at, resolved_at)
   - Analysis (id, incident_id, claude_response, metrics_snapshot, logs_snapshot, created_at)
   - Service (id, name, namespace, status, last_checked_at)

2. Create migrations in migrations/:
   - 000001_initial_schema.up.sql
   - 000001_initial_schema.down.sql

3. Implement database connection management in database/:
   - Connection pooling
   - Migration runner
   - Health check

4. Create repository pattern for data access

Reference: ../auth-service/backend/database/ and ../auth-service/backend/models/

Deliverables:
- backend/models/*.go
- backend/migrations/*.sql
- backend/database/database.go
- backend/database/migrate.go
```

#### Step 2.3: Backend Agent - External Clients
**Input**: API_SPEC.md, Architecture docs
**Task**: Implement clients for external services

**Prompt for Backend Agent**:
```
You are the Backend Agent implementing external service clients.

Your task (Part 3 - External Clients):
1. Implement clients/prometheus.go:
   - Connect to Prometheus API
   - Query pod restarts: rate(kube_pod_container_status_restarts_total[5m])
   - Query CPU usage: container_cpu_usage_seconds_total
   - Query memory usage: container_memory_usage_bytes
   - Query error rates from custom metrics

2. Implement clients/loki.go:
   - Connect to Loki API
   - Query logs with filters (namespace, severity, time range)
   - Parse and structure log entries

3. Implement clients/kubernetes.go:
   - Use client-go
   - Get pod status and events
   - Get node status
   - List deployments and their health

4. Implement clients/argocd.go:
   - Connect to ArgoCD API
   - Get application sync status
   - Get application health status

5. Implement clients/claude.go:
   - Anthropic API client
   - Send analysis requests
   - Handle rate limiting
   - Parse structured responses

Reference Prometheus API: https://prometheus.io/docs/prometheus/latest/querying/api/
Reference K8s client-go: https://github.com/kubernetes/client-go

Deliverables:
- backend/clients/prometheus.go
- backend/clients/loki.go
- backend/clients/kubernetes.go
- backend/clients/argocd.go
- backend/clients/claude.go
- backend/clients/clients_test.go
```

#### Step 2.4: Backend Agent - Analysis Engine
**Task**: Core monitoring and analysis logic

**Prompt for Backend Agent**:
```
You are the Backend Agent implementing the core analysis engine.

Your task (Part 4 - Analysis Engine):
1. Implement services/monitoring_service.go:
   - CollectMetrics() - gather data from all sources
   - AnalyzeWithClaude() - send to Claude for analysis
   - StoreIncident() - save to database
   - SendAlert() - trigger notifications

2. Implement services/analysis_agent.go:
   - Background worker that runs every 5 minutes
   - Orchestrates data collection → Claude analysis → storage → alerts
   - Error handling and retry logic

3. Create the Claude prompt template:
   - Structure the prompt with metrics, logs, events
   - Request specific JSON response format
   - Include context about services and baseline metrics

4. Implement services/chat_service.go:
   - Handle user questions to Claude
   - Fetch relevant context (recent metrics, logs)
   - Return conversational responses

Example Claude Prompt Structure:
```
You are a platform reliability engineer analyzing Kubernetes infrastructure.

CURRENT STATE:
Metrics: {prometheus_data}
Recent Logs: {loki_logs}
K8s Events: {k8s_events}
ArgoCD Status: {argocd_status}

BASELINE:
- Normal pod restart rate: < 1 per hour
- Normal CPU usage: 30-60%
- Normal memory usage: 40-70%
- Normal error rate: < 0.1%

Analyze the data and respond in JSON:
{
  "severity": "critical|warning|info",
  "summary": "brief summary",
  "root_cause": "detailed analysis",
  "immediate_actions": ["step 1", "step 2"],
  "preventive_measures": ["measure 1", "measure 2"],
  "affected_services": ["service1"],
  "estimated_impact": "description"
}
```

Deliverables:
- backend/services/monitoring_service.go
- backend/services/analysis_agent.go
- backend/services/chat_service.go
- backend/services/claude_prompts.go
```

#### Step 2.5: Backend Agent - API Endpoints
**Task**: REST API and WebSocket server

**Prompt for Backend Agent**:
```
You are the Backend Agent implementing API endpoints.

Your task (Part 5 - API):
1. Implement controllers/incident_controller.go:
   - GET /api/incidents - list incidents (with pagination)
   - GET /api/incidents/:id - get incident details
   - PATCH /api/incidents/:id - update incident (resolve, add notes)
   - GET /api/incidents/active - get active incidents

2. Implement controllers/monitoring_controller.go:
   - GET /api/services - list all monitored services
   - GET /api/services/:id/metrics - get service metrics
   - POST /api/monitoring/run-check - trigger immediate analysis

3. Implement controllers/chat_controller.go:
   - POST /api/chat - send message to Claude
   - GET /api/chat/history - get chat history

4. Implement controllers/websocket_controller.go:
   - WebSocket endpoint /ws
   - Broadcast incident updates
   - Broadcast service status changes

5. Set up routes in handlers/router.go:
   - Group routes logically
   - Add middleware (CORS, auth, logging)
   - Health check endpoint

6. Add middleware/:
   - auth.go (JWT validation)
   - logging.go (request logging)
   - cors.go (CORS configuration)

Deliverables:
- backend/controllers/*.go
- backend/handlers/router.go
- backend/middleware/*.go
```

---

### Phase 3: Frontend Development (Days 6-8)

#### Step 3.1: Frontend Agent - Project Setup
**Input**: API_SPEC.md, Architecture docs
**Task**: Initialize React project

**Prompt for Frontend Agent**:
```
You are the Frontend Agent for ClaudeOps platform.

Context: Building a real-time monitoring dashboard with Claude chat interface.

Your task (Part 1 - Setup):
1. Initialize Vite + React + TypeScript project
2. Set up project structure:
   - src/components/ (reusable UI components)
   - src/pages/ (page components)
   - src/hooks/ (custom React hooks)
   - src/lib/ (utilities, API client)
   - src/types/ (TypeScript interfaces)

3. Install dependencies:
   - React Router for routing
   - React Query for data fetching
   - WebSocket client
   - Tailwind CSS
   - shadcn/ui components
   - Recharts for metrics visualization
   - date-fns for date formatting

4. Set up Tailwind CSS and shadcn/ui
5. Create API client with environment variables
6. Create TypeScript types for API responses

Reference: ../auth-service/frontend for patterns

Deliverables:
- frontend/package.json
- frontend/vite.config.ts
- frontend/tailwind.config.js
- frontend/src/lib/api.ts
- frontend/src/types/index.ts
```

#### Step 3.2: Frontend Agent - Core Components
**Task**: Build reusable UI components

**Prompt for Frontend Agent**:
```
You are the Frontend Agent building UI components.

Your task (Part 2 - Components):
1. Create core components:
   - IncidentCard.tsx - displays incident with severity badge
   - ServiceStatusCard.tsx - shows service health
   - MetricChart.tsx - visualizes metrics over time
   - AlertBanner.tsx - shows critical alerts
   - LoadingSpinner.tsx
   - ErrorBoundary.tsx

2. Use shadcn/ui primitives:
   - Card, Badge, Button, Alert
   - Dialog for incident details
   - Tabs for switching views

3. Make components responsive (mobile-first)
4. Add proper TypeScript props interfaces
5. Use Tailwind for styling (no custom CSS)

Deliverables:
- frontend/src/components/*.tsx
```

#### Step 3.3: Frontend Agent - Dashboard Page
**Task**: Main dashboard view

**Prompt for Frontend Agent**:
```
You are the Frontend Agent building the dashboard.

Your task (Part 3 - Dashboard):
1. Create pages/Dashboard.tsx:
   - Top banner showing overall platform status
   - Active incidents section (sorted by severity)
   - Service health matrix (grid layout)
   - Recent activity timeline

2. Implement real-time updates:
   - WebSocket connection in useWebSocket.ts hook
   - Auto-update when new incidents arrive
   - Show toast notifications for critical issues

3. Add filtering and sorting:
   - Filter by severity
   - Filter by service
   - Sort by time/severity

4. Implement auto-refresh every 30 seconds (configurable)

Layout:
┌──────────────────────────────────────────┐
│  🚦 Platform Status: 2 Issues            │
├──────────────────────────────────────────┤
│  🔴 CRITICAL: Payment Service Down       │
│  [View] [Resolve]                        │
├──────────────────────────────────────────┤
│  📊 Service Health Matrix                │
│  [Service Cards Grid]                    │
├──────────────────────────────────────────┤
│  📜 Recent Activity                      │
│  [Timeline]                              │
└──────────────────────────────────────────┘

Deliverables:
- frontend/src/pages/Dashboard.tsx
- frontend/src/hooks/useWebSocket.ts
- frontend/src/hooks/useIncidents.ts
```

#### Step 3.4: Frontend Agent - Chat Interface
**Task**: Claude chat component

**Prompt for Frontend Agent**:
```
You are the Frontend Agent building the chat interface.

Your task (Part 4 - Chat):
1. Create pages/Chat.tsx:
   - Chat message list (scrollable)
   - Input box with send button
   - Loading indicator while waiting for Claude
   - Message formatting (markdown support)

2. Implement chat functionality:
   - Send message to /api/chat
   - Display user messages and Claude responses
   - Handle streaming responses (if implemented)
   - Show typing indicator

3. Add suggested prompts:
   - "Why is [service] slow?"
   - "Show me errors from the last hour"
   - "What's the status of recent deployments?"

4. Store chat history in localStorage

UI:
┌──────────────────────────────────────────┐
│  💬 Ask Claude                           │
├──────────────────────────────────────────┤
│  [Suggested prompts as chips]            │
├──────────────────────────────────────────┤
│  User: Why is payment-service slow?      │
│                                          │
│  Claude: Based on the metrics, I can    │
│  see that payment-service has...        │
├──────────────────────────────────────────┤
│  [Type your question...]         [Send] │
└──────────────────────────────────────────┘

Deliverables:
- frontend/src/pages/Chat.tsx
- frontend/src/components/ChatMessage.tsx
- frontend/src/hooks/useChat.ts
```

#### Step 3.5: Frontend Agent - Routing & Navigation
**Task**: App shell and navigation

**Prompt for Frontend Agent**:
```
You are the Frontend Agent implementing navigation.

Your task (Part 5 - App Shell):
1. Create App.tsx:
   - React Router setup
   - Routes: /, /incidents/:id, /chat, /services
   - Layout wrapper with sidebar

2. Create components/Layout.tsx:
   - Sidebar navigation
   - Header with platform status indicator
   - User menu (future: auth)

3. Create pages/IncidentDetail.tsx:
   - Full incident details
   - Claude's analysis
   - Remediation steps (checklist)
   - Related metrics/logs
   - Timeline of updates

4. Add keyboard shortcuts:
   - / to focus search
   - c to open chat
   - r to refresh

Deliverables:
- frontend/src/App.tsx
- frontend/src/components/Layout.tsx
- frontend/src/pages/IncidentDetail.tsx
```

---

### Phase 4: DevOps & Deployment (Days 9-10)

#### Step 4.1: DevOps Agent - Containerization
**Input**: Backend and Frontend code
**Task**: Create Docker images

**Prompt for DevOps Agent**:
```
You are the DevOps Agent for ClaudeOps platform.

Your task (Part 1 - Docker):
1. Create backend/Dockerfile:
   - Multi-stage build
   - Use golang:1.23 as builder
   - Use alpine for final image
   - Copy binary and necessary files
   - Run as non-root user

2. Create frontend/Dockerfile:
   - Use oven/bun for build
   - Build production bundle
   - Use nginx:alpine for serving
   - Copy built files to nginx html
   - Configure nginx for SPA routing

3. Create docker-compose.yml for local development:
   - PostgreSQL service
   - Redis service
   - Backend service (with volume mounts for hot reload)
   - Frontend service (with volume mounts)
   - Environment variables

4. Create .dockerignore files

Reference: ../auth-service/ for patterns

Deliverables:
- backend/Dockerfile
- frontend/Dockerfile
- docker-compose.yml
- .dockerignore files
```

#### Step 4.2: DevOps Agent - Helm Chart
**Task**: Kubernetes deployment configuration

**Prompt for DevOps Agent**:
```
You are the DevOps Agent creating Helm charts.

Your task (Part 2 - Helm):
1. Create Helm chart structure in charts/claudeops-platform/:
   - Chart.yaml
   - values.yaml
   - templates/deployment.yaml (backend & frontend)
   - templates/service.yaml
   - templates/ingress.yaml
   - templates/configmap.yaml
   - templates/secret.yaml
   - templates/serviceaccount.yaml
   - templates/rbac.yaml

2. Configure backend deployment:
   - Resource limits/requests
   - Health checks (liveness, readiness)
   - Environment variables from configmap/secrets
   - Service account for K8s API access

3. Configure RBAC:
   - ServiceAccount for backend
   - ClusterRole with permissions:
     - pods: get, list, watch
     - events: get, list
     - nodes: get, list
     - deployments: get, list
   - ClusterRoleBinding

4. Configure ingress:
   - Traefik ingress class
   - TLS with cert-manager
   - Host: claudeops.vibeoholic.com

5. values.yaml structure:
   - Image tags
   - Replicas
   - Resources
   - Secrets (Anthropic API key, DB credentials)
   - Ingress configuration

Reference: ../auth-service/charts/ for patterns

Deliverables:
- charts/claudeops-platform/Chart.yaml
- charts/claudeops-platform/values.yaml
- charts/claudeops-platform/templates/*.yaml
```

#### Step 4.3: DevOps Agent - CI/CD Pipeline
**Task**: GitHub Actions workflow

**Prompt for DevOps Agent**:
```
You are the DevOps Agent setting up CI/CD.

Your task (Part 3 - CI/CD):
1. Create .github/workflows/backend.yml:
   - Trigger on push to main (backend changes)
   - Run tests
   - Build Docker image
   - Push to ghcr.io/frallan97/claudeops-backend
   - Tag with commit SHA and 'latest'

2. Create .github/workflows/frontend.yml:
   - Trigger on push to main (frontend changes)
   - Run type checking
   - Build production bundle
   - Build Docker image
   - Push to ghcr.io/frallan97/claudeops-frontend

3. Create .github/workflows/helm.yml:
   - Trigger on push to main (charts changes)
   - Lint Helm chart
   - Package chart
   - Create GitHub release

4. Add workflow secrets documentation

Reference: ../auth-service/.github/workflows/

Deliverables:
- .github/workflows/backend.yml
- .github/workflows/frontend.yml
- .github/workflows/helm.yml
```

#### Step 4.4: DevOps Agent - Monitoring & Observability
**Task**: Add monitoring for ClaudeOps itself

**Prompt for DevOps Agent**:
```
You are the DevOps Agent adding observability.

Your task (Part 4 - Monitoring):
1. Add Prometheus metrics to backend:
   - HTTP request duration
   - HTTP request count (by status code)
   - Claude API call duration
   - Claude API call count
   - Background job run duration
   - Active incidents count
   - Database query duration

2. Create ServiceMonitor in charts/templates/:
   - Scrape /metrics endpoint
   - Labels for Prometheus to discover

3. Create Grafana dashboard JSON:
   - Dashboard for ClaudeOps metrics
   - Panels: request rate, latency, errors
   - Claude API usage
   - Incident trends

4. Add structured logging:
   - JSON log format
   - Log levels
   - Request ID tracking

Deliverables:
- backend/metrics.go
- charts/templates/servicemonitor.yaml
- charts/grafana-dashboard.json
```

---

### Phase 5: Testing & Quality (Days 11-12)

#### Step 5.1: QA Agent - Backend Tests
**Input**: Backend code
**Task**: Comprehensive testing

**Prompt for QA Agent**:
```
You are the QA Agent ensuring code quality.

Your task (Part 1 - Backend Tests):
1. Create unit tests for services/:
   - Test monitoring_service.go (mock external clients)
   - Test analysis_agent.go
   - Test chat_service.go

2. Create integration tests:
   - Test database operations
   - Test API endpoints (use httptest)
   - Test Claude client (mock responses)

3. Create test helpers:
   - Mock Prometheus responses
   - Mock Loki responses
   - Mock K8s client
   - Test database setup/teardown

4. Add table-driven tests for multiple scenarios

5. Ensure test coverage > 70%

Reference: ../hackaton-web2/backend for test patterns

Commands:
- go test ./...
- go test -cover ./...
- go test -v -run TestName

Deliverables:
- backend/services/*_test.go
- backend/controllers/*_test.go
- backend/testhelpers/
- backend/integration_test.go
```

#### Step 5.2: QA Agent - Frontend Tests
**Task**: Frontend testing

**Prompt for QA Agent**:
```
You are the QA Agent testing the frontend.

Your task (Part 2 - Frontend Tests):
1. Test components with React Testing Library:
   - IncidentCard component
   - ServiceStatusCard component
   - Dashboard page

2. Test hooks:
   - useIncidents
   - useWebSocket
   - useChat

3. Test user interactions:
   - Clicking buttons
   - Filtering incidents
   - Sending chat messages

4. Mock API responses

Commands:
- bun test

Deliverables:
- frontend/src/components/*.test.tsx
- frontend/src/hooks/*.test.ts
- frontend/src/__tests__/
```

#### Step 5.3: QA Agent - Security Review
**Task**: Security audit

**Prompt for QA Agent**:
```
You are the QA Agent performing security review.

Your task (Part 3 - Security):
1. Review backend for security issues:
   - SQL injection prevention (use parameterized queries)
   - Input validation
   - Authentication implementation
   - Secret management (no hardcoded secrets)
   - CORS configuration

2. Review frontend:
   - XSS prevention
   - Secure WebSocket connection
   - Environment variable handling

3. Review Kubernetes configs:
   - RBAC permissions (principle of least privilege)
   - Secret encryption
   - Network policies (future)

4. Create SECURITY.md with:
   - Security best practices
   - Vulnerability reporting process

Deliverables:
- docs/SECURITY_AUDIT.md
- SECURITY.md
- List of security improvements
```

---

### Phase 6: Documentation (Days 13-14)

#### Step 6.1: Documentation Agent - Technical Docs
**Input**: All code and configurations
**Task**: Complete documentation

**Prompt for Documentation Agent**:
```
You are the Documentation Agent creating comprehensive docs.

Your task (Part 1 - Technical Docs):
1. Create docs/DEVELOPMENT.md:
   - Local development setup
   - Running tests
   - Code structure explanation
   - Adding new features

2. Create docs/DEPLOYMENT.md:
   - Prerequisites
   - Deploying to Kubernetes
   - Configuration options
   - Troubleshooting

3. Update backend/README.md:
   - API endpoints documentation
   - Environment variables
   - Running locally

4. Update frontend/README.md:
   - Component overview
   - State management
   - Styling guide

5. Create docs/API_REFERENCE.md:
   - Complete API endpoint documentation
   - Request/response examples
   - Authentication

Deliverables:
- docs/DEVELOPMENT.md
- docs/DEPLOYMENT.md
- backend/README.md
- frontend/README.md
- docs/API_REFERENCE.md
```

#### Step 6.2: Documentation Agent - User Guides
**Task**: End-user documentation

**Prompt for Documentation Agent**:
```
You are the Documentation Agent writing user guides.

Your task (Part 2 - User Guides):
1. Create docs/USER_GUIDE.md:
   - Overview of ClaudeOps
   - Navigating the dashboard
   - Understanding incidents
   - Using the chat interface
   - Responding to alerts

2. Create docs/RUNBOOKS.md:
   - Common scenarios and how to respond
   - "Service is down" runbook
   - "High CPU usage" runbook
   - "Database connection issues" runbook

3. Create docs/FAQ.md:
   - Common questions
   - Troubleshooting tips

4. Add inline code comments:
   - Complex logic explanations
   - Claude prompt engineering rationale

Deliverables:
- docs/USER_GUIDE.md
- docs/RUNBOOKS.md
- docs/FAQ.md
```

#### Step 6.3: Documentation Agent - Architecture Diagrams
**Task**: Visual documentation

**Prompt for Documentation Agent**:
```
You are the Documentation Agent creating visual docs.

Your task (Part 3 - Diagrams):
1. Create architecture diagrams (use Mermaid or ASCII):
   - System architecture
   - Data flow diagram
   - Deployment diagram
   - Sequence diagram for incident analysis

2. Create workflow diagrams:
   - Background agent workflow
   - Incident lifecycle
   - Chat interaction flow

3. Add to docs/ARCHITECTURE.md

Use Mermaid syntax for GitHub rendering.

Deliverables:
- Updated docs/ARCHITECTURE.md with diagrams
```

---

## 🔄 Coordination Protocol

### Agent Communication

Each agent outputs their work to designated files/directories. The human coordinator reviews and approves before the next agent proceeds.

### Handoff Checklist

When an agent completes their work:

1. **Create a handoff document** in `docs/.agent-handoffs/`:
   - What was completed
   - Known issues or limitations
   - What the next agent needs to know
   - Files modified

2. **Tag completion** in task tracking

3. **Request review** from human coordinator

### Example Handoff Document

```markdown
# Handoff: Backend Agent → Frontend Agent

## Completed Work
- ✅ REST API implemented
- ✅ WebSocket endpoint at /ws
- ✅ Claude integration working
- ✅ Database migrations created

## API Endpoints Available
- GET /api/incidents
- GET /api/services
- POST /api/chat
- WebSocket: ws://localhost:8080/ws

## Known Issues
- Rate limiting not yet implemented
- Authentication is placeholder (returns mock user)

## For Frontend Agent
- API base URL: http://localhost:8080/api
- WebSocket broadcasts incidents in real-time
- See docs/API_SPEC.md for full endpoint docs
- Example responses in backend/examples/

## Files Created
- backend/controllers/*.go
- backend/services/*.go
- backend/clients/*.go
```

---

## 📊 Progress Tracking

Create a `PROGRESS.md` file to track completion:

```markdown
# ClaudeOps Development Progress

## Phase 1: Architecture ✅
- [x] System design
- [x] API specification
- [x] Database schema

## Phase 2: Backend 🔄
- [x] Project setup
- [x] Database layer
- [x] External clients
- [x] Analysis engine
- [ ] API endpoints

## Phase 3: Frontend ⏳
- [ ] Project setup
- [ ] Core components
- [ ] Dashboard
- [ ] Chat interface
- [ ] Navigation

## Phase 4: DevOps ⏳
- [ ] Docker
- [ ] Helm charts
- [ ] CI/CD
- [ ] Monitoring

## Phase 5: Testing ⏳
- [ ] Backend tests
- [ ] Frontend tests
- [ ] Security review

## Phase 6: Documentation ⏳
- [ ] Technical docs
- [ ] User guides
- [ ] Diagrams
```

---

## 🚀 Getting Started

### Step 1: Initialize Project
```bash
cd claudeops-platform
git init
git add .
git commit -m "Initial commit with agent workflow"
```

### Step 2: Start with Architect Agent
Use the prompt from Phase 1, Step 1.1 above in Claude.

### Step 3: Review and Proceed
After each agent completes their work, review output and approve next phase.

### Step 4: Coordinate Agents
Use this workflow document to guide each agent's tasks.

---

## 💡 Tips for Success

1. **Clear Context**: Give each agent context about previous work
2. **Incremental Progress**: Don't try to do everything at once
3. **Review Checkpoints**: Human review between phases prevents compounding errors
4. **Reference Projects**: Point agents to existing code patterns in the monorepo
5. **Explicit Deliverables**: Each prompt specifies exact files to create
6. **Use Handoffs**: Handoff documents help maintain context between agents

---

## 🎯 Success Criteria

By following this workflow, you'll have:

✅ Production-ready ClaudeOps platform
✅ Comprehensive documentation
✅ Well-tested codebase
✅ Kubernetes-ready deployment
✅ Portfolio piece demonstrating AI-augmented development

**This multi-agent approach showcases:**
- Advanced Claude API usage
- Team orchestration skills
- Production software engineering practices
- DevOps and infrastructure knowledge
- Documentation excellence

Perfect for the Anthropic application! 🚀
