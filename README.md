# ClaudeOps Platform

**AI-Powered Platform Reliability Intelligence**

An internal developer platform that uses Claude AI to monitor, analyze, and provide actionable insights about your Kubernetes infrastructure and applications.

## 🎯 Project Vision

ClaudeOps transforms traditional monitoring into intelligent platform reliability engineering. Instead of just showing metrics, it uses Claude to:

- Perform root cause analysis on incidents
- Provide actionable remediation steps
- Predict potential issues before they become outages
- Answer natural language questions about your platform
- Generate automated runbooks and post-mortems

## 🏗️ Architecture

```
┌─────────────────────────────────────────────┐
│         React TypeScript Frontend           │
│  - Real-time incident dashboard             │
│  - Claude chat interface                    │
│  - Service health matrix                    │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────┴──────────────────────────┐
│         Go Backend API                      │
│  - REST API endpoints                       │
│  - WebSocket for real-time updates          │
│  - Background analysis agent                │
│  - Claude integration layer                 │
└──────┬──────────────────────────────────────┘
       │
       ├─→ Prometheus (metrics)
       ├─→ Loki (logs)
       ├─→ Kubernetes API (events, status)
       ├─→ ArgoCD API (deployment status)
       └─→ Anthropic Claude API (analysis)
```

## 🚀 Core Features

### 1. Intelligent Monitoring Agent
- Runs every 5 minutes (configurable)
- Collects metrics, logs, K8s events
- Sends data to Claude for analysis
- Stores incidents with AI-generated insights

### 2. Real-time Dashboard
- Live platform health status
- Incident timeline with Claude's analysis
- Service health matrix
- Resource usage trends

### 3. Claude Chat Interface
- Ask questions: "Why is payment-service slow?"
- Get deployment status: "Is auth-service up to date?"
- Query logs: "Show me errors from the last hour"

### 4. Automated Remediation (Future)
- Claude suggests fixes
- User approves execution
- Agent applies changes to K8s cluster

## 🛠️ Technology Stack

**Backend:**
- Go 1.23+
- Gin web framework
- PostgreSQL (incident storage)
- Redis (caching, rate limiting)
- Anthropic Claude API
- Prometheus client
- Kubernetes client-go

**Frontend:**
- React 18 + TypeScript
- Vite build tool
- Bun runtime
- Tailwind CSS + shadcn/ui
- WebSocket for real-time updates
- React Query for data fetching

**Infrastructure:**
- Kubernetes (k3s)
- Helm charts
- ArgoCD for deployment
- Traefik ingress
- cert-manager for TLS

## 📋 Multi-Agent Development Workflow

This project is designed to be built using a **Claude Agent Team** approach. See detailed documentation:

- **[AGENT_WORKFLOW.md](./docs/AGENT_WORKFLOW.md)** - Complete multi-agent orchestration guide
- **[.agents/](./docs/.agents/)** - Individual agent role definitions

### Agent Roles

1. **Architect Agent** - System design, technology decisions
2. **Backend Agent** - Go API, Claude integration, monitoring
3. **Frontend Agent** - React UI, real-time dashboard
4. **DevOps Agent** - Kubernetes, Helm, deployment
5. **QA Agent** - Testing, validation, security
6. **Documentation Agent** - API docs, guides, runbooks

## 🎓 Why This Project?

This project demonstrates key competencies for the **Anthropic Senior Software Engineer, Business Technology** role:

✅ **Claude Integration** - Uses Claude API for intelligent analysis
✅ **Internal Tools** - Increases developer productivity
✅ **Full-Stack** - React, TypeScript, Go
✅ **Security & IAM** - RBAC, authentication, authorization
✅ **User-Centric Design** - Intuitive UI for complex operations
✅ **Operational Excellence** - Monitoring, reliability, incident response
✅ **Multi-Agent Workflows** - Advanced AI orchestration

## 🚦 Getting Started

### Prerequisites

```bash
# Required tools
- Go 1.23+
- Bun (NOT Node.js)
- Docker & Docker Compose
- kubectl
- Helm
- Access to Kubernetes cluster
- Anthropic API key
```

### Development Setup

```bash
# 1. Clone and setup
git clone <repo-url>
cd claudeops-platform

# 2. Backend setup
cd backend
cp .env.example .env
# Edit .env with your credentials
go mod download
air  # Hot reloading

# 3. Frontend setup (separate terminal)
cd frontend
bun install
bun dev

# 4. Local database
docker-compose up -d
```

### Deployment

```bash
# Deploy to Kubernetes
helm install claudeops ./charts/claudeops-platform \
  --namespace claudeops \
  --create-namespace \
  --set secrets.anthropicApiKey=$ANTHROPIC_API_KEY
```

## 📊 Project Status

- [ ] **Phase 1: MVP** (Week 1-2)
  - [ ] Backend API with Claude integration
  - [ ] Prometheus & K8s data collection
  - [ ] Basic incident analysis
  - [ ] Simple frontend dashboard

- [ ] **Phase 2: Enhanced Intelligence** (Week 3-4)
  - [ ] Loki log analysis
  - [ ] Pattern recognition & trends
  - [ ] Chat interface
  - [ ] Historical incident database

- [ ] **Phase 3: Automation** (Week 5-6)
  - [ ] Automated remediation (with approval)
  - [ ] Runbook generation
  - [ ] Post-mortem reports
  - [ ] Slack integration

- [ ] **Phase 4: Advanced Features** (Week 7+)
  - [ ] Predictive alerting
  - [ ] Cost optimization insights
  - [ ] Security scanning integration
  - [ ] Custom alert rules

## 🤝 Contributing

This is a portfolio project demonstrating AI-augmented development practices. The multi-agent workflow in `docs/AGENT_WORKFLOW.md` shows how different specialized agents collaborate to build production-ready software.

## 📄 License

MIT License - See LICENSE file

## 🔗 Related Projects

- **auth-service** - JWT authentication service
- **payment-service** - Payment processing
- **feedback-service** - User feedback system
- **k3s-infra** - Kubernetes infrastructure as code

---

**Built for the Anthropic Senior Software Engineer, Business Technology role application**

*Demonstrating AI-powered internal tools that increase productivity and operational excellence*
