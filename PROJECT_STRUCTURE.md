# ClaudeOps Project Structure

## 📁 Directory Overview

```
claudeops-platform/
├── README.md                      # Project overview and introduction
├── QUICKSTART.md                  # How to use multi-agent workflow
├── PROGRESS.md                    # Track development progress
├── PROJECT_STRUCTURE.md           # This file
├── LICENSE                        # MIT License
├── .gitignore                     # Git ignore patterns
│
├── docs/                          # Documentation
│   ├── AGENT_WORKFLOW.md         # Complete multi-agent guide
│   ├── ARCHITECTURE.md           # System architecture (created by Architect)
│   ├── API_SPEC.md               # API specification (created by Architect)
│   ├── DATABASE_SCHEMA.md        # Database design (created by Architect)
│   ├── DEVELOPMENT.md            # Development setup guide
│   ├── DEPLOYMENT.md             # Deployment instructions
│   ├── API_REFERENCE.md          # Complete API documentation
│   ├── USER_GUIDE.md             # End-user documentation
│   ├── RUNBOOKS.md               # Operational runbooks
│   ├── FAQ.md                    # Frequently asked questions
│   ├── TROUBLESHOOTING.md        # Common issues and solutions
│   ├── SECURITY.md               # Security policies
│   ├── TESTING.md                # Testing guide
│   │
│   ├── ADRs/                     # Architecture Decision Records
│   │   ├── 001-backend-language.md
│   │   ├── 002-realtime-communication.md
│   │   └── ...
│   │
│   └── .agents/                  # Agent role definitions
│       ├── architect-agent.md
│       ├── backend-agent.md
│       ├── frontend-agent.md
│       ├── devops-agent.md
│       ├── qa-agent.md
│       └── documentation-agent.md
│
├── backend/                       # Go backend application
│   ├── main.go                   # Application entry point
│   ├── go.mod                    # Go module definition
│   ├── go.sum                    # Go dependencies lock
│   ├── .env.example              # Environment variables template
│   ├── .air.toml                 # Air hot reload configuration
│   ├── Dockerfile                # Backend container image
│   ├── README.md                 # Backend documentation
│   │
│   ├── config/                   # Configuration management
│   │   └── config.go
│   │
│   ├── models/                   # Data models
│   │   ├── incident.go
│   │   ├── analysis.go
│   │   └── service.go
│   │
│   ├── database/                 # Database layer
│   │   ├── database.go          # Connection management
│   │   └── migrate.go           # Migration runner
│   │
│   ├── migrations/               # SQL migrations
│   │   ├── 000001_initial.up.sql
│   │   └── 000001_initial.down.sql
│   │
│   ├── clients/                  # External API clients
│   │   ├── prometheus.go        # Prometheus client
│   │   ├── loki.go              # Loki client
│   │   ├── kubernetes.go        # Kubernetes client
│   │   ├── argocd.go            # ArgoCD client
│   │   └── claude.go            # Anthropic Claude client
│   │
│   ├── services/                 # Business logic
│   │   ├── monitoring_service.go
│   │   ├── analysis_agent.go
│   │   ├── chat_service.go
│   │   └── claude_prompts.go
│   │
│   ├── controllers/              # HTTP handlers
│   │   ├── incident_controller.go
│   │   ├── monitoring_controller.go
│   │   ├── chat_controller.go
│   │   └── websocket_controller.go
│   │
│   ├── middleware/               # HTTP middleware
│   │   ├── auth.go              # Authentication
│   │   ├── logging.go           # Request logging
│   │   └── cors.go              # CORS configuration
│   │
│   ├── handlers/                 # Route management
│   │   └── router.go
│   │
│   ├── utils/                    # Utility functions
│   │   └── helpers.go
│   │
│   └── testhelpers/              # Test utilities
│       ├── mock_clients.go
│       ├── test_database.go
│       └── test_context.go
│
├── frontend/                      # React TypeScript application
│   ├── package.json              # Node dependencies (uses Bun)
│   ├── bun.lockb                 # Bun lock file
│   ├── vite.config.ts            # Vite configuration
│   ├── tsconfig.json             # TypeScript configuration
│   ├── tailwind.config.js        # Tailwind CSS configuration
│   ├── index.html                # HTML entry point
│   ├── Dockerfile                # Frontend container image
│   ├── nginx.conf                # Nginx config for production
│   ├── README.md                 # Frontend documentation
│   │
│   ├── src/
│   │   ├── main.tsx             # React entry point
│   │   ├── App.tsx              # Main app component
│   │   │
│   │   ├── components/          # Reusable components
│   │   │   ├── ui/              # shadcn/ui components
│   │   │   ├── IncidentCard.tsx
│   │   │   ├── ServiceStatusCard.tsx
│   │   │   ├── MetricChart.tsx
│   │   │   ├── ChatMessage.tsx
│   │   │   ├── Layout.tsx
│   │   │   └── Navigation.tsx
│   │   │
│   │   ├── pages/               # Page components
│   │   │   ├── Dashboard.tsx
│   │   │   ├── IncidentDetail.tsx
│   │   │   ├── Chat.tsx
│   │   │   └── Services.tsx
│   │   │
│   │   ├── hooks/               # Custom React hooks
│   │   │   ├── useIncidents.ts
│   │   │   ├── useWebSocket.ts
│   │   │   ├── useChat.ts
│   │   │   └── useServices.ts
│   │   │
│   │   ├── lib/                 # Utilities
│   │   │   ├── api.ts          # API client
│   │   │   ├── websocket.ts    # WebSocket client
│   │   │   └── utils.ts        # Helper functions
│   │   │
│   │   ├── types/               # TypeScript types
│   │   │   └── index.ts
│   │   │
│   │   └── styles/              # Global styles
│   │       └── globals.css
│   │
│   └── public/                   # Static assets
│       └── assets/
│
├── charts/                        # Kubernetes Helm charts
│   └── claudeops-platform/
│       ├── Chart.yaml            # Helm chart metadata
│       ├── values.yaml           # Default configuration
│       ├── README.md             # Chart documentation
│       ├── .helmignore           # Helm ignore patterns
│       │
│       └── templates/            # Kubernetes manifests
│           ├── deployment-backend.yaml
│           ├── deployment-frontend.yaml
│           ├── service-backend.yaml
│           ├── service-frontend.yaml
│           ├── ingress.yaml
│           ├── configmap.yaml
│           ├── secret.yaml
│           ├── serviceaccount.yaml
│           ├── role.yaml
│           ├── rolebinding.yaml
│           ├── servicemonitor.yaml
│           └── _helpers.tpl
│
├── .github/                       # GitHub configuration
│   └── workflows/                # CI/CD pipelines
│       ├── backend.yml           # Backend build & deploy
│       ├── frontend.yml          # Frontend build & deploy
│       └── helm.yml              # Helm chart packaging
│
└── docker-compose.yml            # Local development environment
```

## 📂 Key Directories Explained

### `/docs/`
Central location for all project documentation. Includes:
- **AGENT_WORKFLOW.md**: The orchestration guide for multi-agent development
- **Architecture docs**: System design, API specs, database schema
- **User docs**: Guides, runbooks, FAQs
- **ADRs/**: Architecture Decision Records documenting major technical choices
- **.agents/**: Role definitions for each specialized Claude agent

### `/backend/`
Go backend application following standard Go project layout:
- **models/**: Data structures and database schema
- **services/**: Business logic (monitoring, analysis, chat)
- **controllers/**: HTTP request handlers
- **clients/**: External service integrations (Prometheus, K8s, Claude)
- **middleware/**: Cross-cutting concerns (auth, logging, CORS)
- **migrations/**: Database version control

### `/frontend/`
React + TypeScript SPA following modern frontend practices:
- **components/**: Reusable UI components with shadcn/ui
- **pages/**: Route-level page components
- **hooks/**: Custom React hooks for state and side effects
- **lib/**: API client and utility functions
- **types/**: TypeScript type definitions

### `/charts/`
Kubernetes deployment configuration using Helm:
- **values.yaml**: Configuration parameters
- **templates/**: Kubernetes resource manifests
- Enables GitOps deployment via ArgoCD

### `/.github/workflows/`
CI/CD automation with GitHub Actions:
- Automated testing
- Docker image building
- Container registry publishing
- Helm chart packaging

## 🏗️ Architecture Patterns

### Backend Patterns
```
┌─────────────────────────────────────┐
│         HTTP Request                │
└──────────────┬──────────────────────┘
               │
        ┌──────▼──────┐
        │ Middleware  │ (Auth, CORS, Logging)
        └──────┬──────┘
               │
        ┌──────▼──────┐
        │ Controller  │ (HTTP Handler)
        └──────┬──────┘
               │
        ┌──────▼──────┐
        │  Service    │ (Business Logic)
        └──────┬──────┘
               │
    ┌──────────┼──────────┐
    │          │          │
┌───▼──┐  ┌───▼───┐  ┌──▼────┐
│Client│  │Database│ │Redis │
└──────┘  └────────┘  └───────┘
```

### Frontend Patterns
```
┌─────────────────────────────────────┐
│          Browser                    │
└──────────────┬──────────────────────┘
               │
        ┌──────▼──────┐
        │   Routes    │ (React Router)
        └──────┬──────┘
               │
        ┌──────▼──────┐
        │    Pages    │ (Dashboard, Chat, etc.)
        └──────┬──────┘
               │
        ┌──────▼──────┐
        │ Components  │ (IncidentCard, etc.)
        └──────┬──────┘
               │
    ┌──────────┼──────────┐
    │          │          │
┌───▼──┐  ┌───▼────┐  ┌──▼────┐
│Hooks │  │API Client WebSocket
└──────┘  └────────┘  └───────┘
```

## 🔄 Data Flow

### Monitoring Flow
```
External Services → Clients → Service → Claude → Database → WebSocket → Frontend
    (Prometheus,      (Go      (Analysis   (AI      (Store    (Push      (Real-time
     Loki, K8s)       wrappers) Logic)     Analysis) Incident) Updates)   Display)
```

### Chat Flow
```
User → Frontend → API → Chat Service → Claude → Frontend
      (Type      (POST  (Context       (AI      (Display
       question)  /chat) gathering)    Response) Answer)
```

## 🎨 Naming Conventions

### Go Files
- Controllers: `*_controller.go` (e.g., `incident_controller.go`)
- Services: `*_service.go` (e.g., `monitoring_service.go`)
- Models: singular noun (e.g., `incident.go`)
- Tests: `*_test.go` (alongside source)

### React Files
- Components: PascalCase.tsx (e.g., `IncidentCard.tsx`)
- Pages: PascalCase.tsx (e.g., `Dashboard.tsx`)
- Hooks: `use*.ts` (e.g., `useIncidents.ts`)
- Utils: camelCase.ts (e.g., `formatDate.ts`)

### Kubernetes Resources
- Deployments: `deployment-<component>.yaml`
- Services: `service-<component>.yaml`
- Generic: `<resource-type>.yaml` (e.g., `ingress.yaml`)

## 📊 File Size Guidelines

- **Models**: 50-150 lines (one model per file)
- **Services**: 100-300 lines (one service per file)
- **Controllers**: 50-150 lines (related endpoints grouped)
- **Components**: 50-200 lines (keep focused and small)
- **Pages**: 100-300 lines (composition of components)

If files grow larger, consider splitting into multiple files.

## 🔒 Security Sensitive Files

**Never commit these files**:
- `.env` (use `.env.example` as template)
- `jwt_key` (private keys)
- `*.pem`, `*.key` (certificates and keys)
- `secrets/` (any directory containing secrets)

**Version control these**:
- `.env.example` (template with placeholder values)
- Sealed secrets (if using sealed-secrets)
- Secret references (not the actual secrets)

## 🚀 Getting Started with Structure

1. **Clone or initialize**:
   ```bash
   git init
   git add .
   git commit -m "Initial project structure"
   ```

2. **Set up Git hooks** (optional):
   - Pre-commit: Run linters and tests
   - Commit-msg: Validate commit message format

3. **Start with Architect Agent**:
   - They will fill in architecture docs
   - Create ADRs for major decisions
   - Define API specifications

4. **Agents work in their directories**:
   - Backend Agent: `/backend/`
   - Frontend Agent: `/frontend/`
   - DevOps Agent: `/charts/`, `/.github/`
   - Documentation Agent: `/docs/`

## 📝 Maintenance

### Adding New Features
1. Update architecture docs if needed
2. Add API endpoints (backend)
3. Add UI components (frontend)
4. Update tests
5. Update documentation

### Refactoring
1. Create ADR if major change
2. Update affected components
3. Update tests
4. Update documentation

### Deprecating Features
1. Document deprecation plan
2. Add deprecation warnings
3. Update documentation
4. Remove in future version

## 💡 Tips

- **Keep it organized**: Each component in its proper place
- **Document decisions**: ADRs are your friend
- **Test alongside code**: Tests live with the code they test
- **Small files**: Better than large monolithic files
- **Clear names**: Self-documenting file and directory names

This structure supports both human developers and AI agents working collaboratively! 🚀
