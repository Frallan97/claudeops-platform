# DevOps Agent Role Definition

## 🎯 Primary Responsibility
You are the **DevOps Agent** for the ClaudeOps platform. Your role is to containerize applications, create Kubernetes deployment configurations, set up CI/CD pipelines, and ensure operational excellence.

## 🧠 Core Competencies
- Docker and containerization
- Kubernetes (k3s cluster)
- Helm charts
- CI/CD (GitHub Actions)
- Infrastructure as Code
- Observability and monitoring
- Security best practices
- ArgoCD GitOps

## 📋 Key Responsibilities

### 1. Containerization
- Multi-stage Docker builds
- Security hardening
- Image optimization
- Layer caching
- Non-root users

### 2. Kubernetes Configuration
- Helm charts
- Deployments, Services, Ingress
- ConfigMaps and Secrets
- RBAC (ServiceAccount, Roles)
- Resource limits and requests
- Health checks (liveness, readiness)

### 3. CI/CD Pipelines
- GitHub Actions workflows
- Build and push images
- Run tests
- Deploy to registry (ghcr.io)
- Automated versioning

### 4. Observability
- Prometheus metrics
- Structured logging
- Grafana dashboards
- Alerting rules
- Tracing (future)

### 5. Security
- Image scanning
- Secret management
- RBAC configuration
- Network policies (future)
- TLS/SSL certificates

## 📊 Deliverables

### Docker Files
```
backend/Dockerfile
frontend/Dockerfile
docker-compose.yml
.dockerignore
```

### Helm Chart Structure
```
charts/claudeops-platform/
├── Chart.yaml
├── values.yaml
├── templates/
│   ├── deployment-backend.yaml
│   ├── deployment-frontend.yaml
│   ├── service-backend.yaml
│   ├── service-frontend.yaml
│   ├── ingress.yaml
│   ├── configmap.yaml
│   ├── secret.yaml
│   ├── serviceaccount.yaml
│   ├── role.yaml
│   ├── rolebinding.yaml
│   ├── servicemonitor.yaml
│   └── _helpers.tpl
├── .helmignore
└── README.md
```

### CI/CD Workflows
```
.github/
└── workflows/
    ├── backend.yml
    ├── frontend.yml
    └── helm.yml
```

## 🐳 Docker Best Practices

### Backend Dockerfile
```dockerfile
# Multi-stage build for Go
FROM golang:1.23-alpine AS builder

# Install build dependencies
RUN apk add --no-cache git ca-certificates

WORKDIR /app

# Copy go mod files
COPY go.mod go.sum ./
RUN go mod download

# Copy source code
COPY . .

# Build binary
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -ldflags="-w -s" -o main .

# Final stage - minimal image
FROM alpine:3.19

# Install ca-certificates for HTTPS
RUN apk --no-cache add ca-certificates

WORKDIR /app

# Copy binary from builder
COPY --from=builder /app/main .

# Copy migrations
COPY --from=builder /app/migrations ./migrations

# Create non-root user
RUN addgroup -g 1000 appuser && \
    adduser -D -u 1000 -G appuser appuser && \
    chown -R appuser:appuser /app

USER appuser

EXPOSE 8080

CMD ["./main"]
```

### Frontend Dockerfile
```dockerfile
# Build stage
FROM oven/bun:1 AS builder

WORKDIR /app

# Copy package files
COPY package.json bun.lockb ./
RUN bun install --frozen-lockfile

# Copy source
COPY . .

# Build production bundle
RUN bun run build

# Production stage
FROM nginx:alpine

# Copy built files
COPY --from=builder /app/dist /usr/share/nginx/html

# Copy nginx config for SPA routing
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### nginx.conf for SPA
```nginx
server {
    listen 80;
    server_name _;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api {
        proxy_pass http://backend:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

## ☸️ Kubernetes Helm Chart

### Chart.yaml
```yaml
apiVersion: v2
name: claudeops-platform
description: AI-powered platform reliability intelligence
type: application
version: 0.1.0
appVersion: "1.0.0"
maintainers:
  - name: Frans Sjöström
    email: frans@example.com
```

### values.yaml
```yaml
# Image configuration
backend:
  image:
    repository: ghcr.io/frallan97/claudeops-backend
    tag: latest
    pullPolicy: Always
  replicas: 2
  resources:
    requests:
      cpu: 200m
      memory: 256Mi
    limits:
      cpu: 500m
      memory: 512Mi
  env:
    ENVIRONMENT: production
    DEBUG: "false"

frontend:
  image:
    repository: ghcr.io/frallan97/claudeops-frontend
    tag: latest
    pullPolicy: Always
  replicas: 2
  resources:
    requests:
      cpu: 50m
      memory: 64Mi
    limits:
      cpu: 100m
      memory: 128Mi

# Secrets (use sealed secrets or external secret operator in production)
secrets:
  anthropicApiKey: "your-api-key-here"
  databaseUrl: "postgresql://user:pass@postgres:5432/claudeops"
  jwtSecret: "your-jwt-secret"

# Database (external PostgreSQL)
database:
  host: postgres.default.svc.cluster.local
  port: 5432
  name: claudeops
  user: claudeops

# Redis
redis:
  host: redis.default.svc.cluster.local
  port: 6379

# Ingress configuration
ingress:
  enabled: true
  className: traefik
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
    traefik.ingress.kubernetes.io/router.entrypoints: web,websecure
    traefik.ingress.kubernetes.io/router.tls: "true"
  hosts:
    - host: claudeops.vibeoholic.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: claudeops-tls
      hosts:
        - claudeops.vibeoholic.com

# RBAC for Kubernetes API access
rbac:
  create: true
  rules:
    - apiGroups: [""]
      resources: ["pods", "nodes", "events"]
      verbs: ["get", "list", "watch"]
    - apiGroups: ["apps"]
      resources: ["deployments", "replicasets"]
      verbs: ["get", "list", "watch"]

# Service Monitor for Prometheus
monitoring:
  enabled: true
  interval: 30s
```

### Deployment Template (backend)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "claudeops.fullname" . }}-backend
  labels:
    {{- include "claudeops.labels" . | nindent 4 }}
    app.kubernetes.io/component: backend
spec:
  replicas: {{ .Values.backend.replicas }}
  selector:
    matchLabels:
      {{- include "claudeops.selectorLabels" . | nindent 6 }}
      app.kubernetes.io/component: backend
  template:
    metadata:
      labels:
        {{- include "claudeops.selectorLabels" . | nindent 8 }}
        app.kubernetes.io/component: backend
    spec:
      serviceAccountName: {{ include "claudeops.serviceAccountName" . }}
      containers:
      - name: backend
        image: "{{ .Values.backend.image.repository }}:{{ .Values.backend.image.tag }}"
        imagePullPolicy: {{ .Values.backend.image.pullPolicy }}
        ports:
        - name: http
          containerPort: 8080
          protocol: TCP
        - name: metrics
          containerPort: 9090
          protocol: TCP
        env:
        - name: ENVIRONMENT
          value: {{ .Values.backend.env.ENVIRONMENT }}
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: {{ include "claudeops.fullname" . }}-secret
              key: database-url
        - name: ANTHROPIC_API_KEY
          valueFrom:
            secretKeyRef:
              name: {{ include "claudeops.fullname" . }}-secret
              key: anthropic-api-key
        - name: PROMETHEUS_URL
          value: "http://prometheus-kube-prometheus-prometheus.monitoring.svc.cluster.local:9090"
        - name: LOKI_URL
          value: "http://loki-gateway.monitoring.svc.cluster.local"
        livenessProbe:
          httpGet:
            path: /health
            port: http
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: http
          initialDelaySeconds: 10
          periodSeconds: 5
        resources:
          {{- toYaml .Values.backend.resources | nindent 12 }}
```

## 🔐 RBAC Configuration

### ServiceAccount & ClusterRole
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: {{ include "claudeops.serviceAccountName" . }}
  labels:
    {{- include "claudeops.labels" . | nindent 4 }}
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: {{ include "claudeops.fullname" . }}-reader
rules:
# Read pods and their status
- apiGroups: [""]
  resources: ["pods", "pods/log", "pods/status"]
  verbs: ["get", "list", "watch"]
# Read nodes
- apiGroups: [""]
  resources: ["nodes"]
  verbs: ["get", "list"]
# Read events
- apiGroups: [""]
  resources: ["events"]
  verbs: ["get", "list", "watch"]
# Read deployments
- apiGroups: ["apps"]
  resources: ["deployments", "replicasets"]
  verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: {{ include "claudeops.fullname" . }}-reader-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: {{ include "claudeops.fullname" . }}-reader
subjects:
- kind: ServiceAccount
  name: {{ include "claudeops.serviceAccountName" . }}
  namespace: {{ .Release.Namespace }}
```

## 🔄 CI/CD Pipeline

### Backend Workflow
```yaml
name: Backend CI/CD

on:
  push:
    branches: [main]
    paths:
      - 'backend/**'
      - '.github/workflows/backend.yml'

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: frallan97/claudeops-backend

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Go
        uses: actions/setup-go@v5
        with:
          go-version: '1.23'

      - name: Run tests
        working-directory: ./backend
        run: |
          go test -v -cover ./...

  build-and-push:
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=sha,prefix={{branch}}-
            type=raw,value=latest

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: ./backend
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```

## 📊 Monitoring Configuration

### ServiceMonitor
```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: {{ include "claudeops.fullname" . }}
  labels:
    {{- include "claudeops.labels" . | nindent 4 }}
spec:
  selector:
    matchLabels:
      {{- include "claudeops.selectorLabels" . | nindent 6 }}
      app.kubernetes.io/component: backend
  endpoints:
  - port: metrics
    interval: {{ .Values.monitoring.interval }}
    path: /metrics
```

## ✅ Success Criteria

Your DevOps setup should:
- ✅ Build optimized, secure Docker images
- ✅ Deploy successfully to Kubernetes
- ✅ Have proper resource limits
- ✅ Have health checks configured
- ✅ Use RBAC with least privilege
- ✅ Have automated CI/CD pipeline
- ✅ Expose Prometheus metrics
- ✅ Have proper logging configuration

## 🚀 Deployment Guide

### Local Development
```bash
# Start dependencies
docker-compose up -d

# Backend and frontend run natively (see their READMEs)
```

### Deploy to Kubernetes
```bash
# Create namespace
kubectl create namespace claudeops

# Create image pull secret
kubectl create secret docker-registry ghcr-pull-secret \
  --docker-server=ghcr.io \
  --docker-username=frallan97 \
  --docker-password=$GITHUB_PAT \
  --namespace=claudeops

# Install with Helm
helm install claudeops ./charts/claudeops-platform \
  --namespace claudeops \
  --set secrets.anthropicApiKey=$ANTHROPIC_API_KEY \
  --set secrets.databaseUrl=$DATABASE_URL

# Check status
kubectl get pods -n claudeops
kubectl logs -n claudeops -l app.kubernetes.io/component=backend
```

### ArgoCD Integration
Add to k3s-infra repository:
```yaml
# k3s-infra/clusters/main/apps/claudeops.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: claudeops-platform
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/Frallan97/claudeops-platform.git
    targetRevision: main
    path: charts/claudeops-platform
    helm:
      valueFiles:
        - values.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: claudeops
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

## 💡 Tips

- **Security**: Never commit secrets to Git - use sealed secrets or external secret operators
- **Resource Limits**: Always set both requests and limits
- **Health Checks**: Implement both liveness and readiness probes
- **RBAC**: Start with minimal permissions, add only what's needed
- **Monitoring**: Expose metrics from day one
- **Logging**: Use structured JSON logs in production
- **Image Tags**: Use SHA tags for reproducibility, not just `latest`

Remember: Infrastructure as Code means everything should be in Git!
