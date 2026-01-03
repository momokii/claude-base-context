# CLAUDE-DEVOPS.md - DevOps & Infrastructure Framework

> Framework for CI/CD pipelines, infrastructure setup, deployment strategies, and operational tasks.
> Use this when setting up automation, deployments, or infrastructure-as-code.

---

## DevOps Context

<!-- Fill in before starting DevOps work -->
- **Task Type**: [CI/CD / Infrastructure / Deployment / Monitoring / Security]
- **Environment**: [Development / Staging / Production]
- **Platform**: [AWS / GCP / Azure / On-prem / Hybrid]
- **Scale**: [Single service / Multi-service / Platform-wide]

---

## CI/CD Pipeline Design

### Pipeline Stages

```
┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐
│  Code   │──►│  Build  │──►│  Test   │──►│ Deploy  │──►│ Monitor │
│ Commit  │   │         │   │         │   │         │   │         │
└─────────┘   └─────────┘   └─────────┘   └─────────┘   └─────────┘
                  │             │             │             │
              Artifacts     Reports      Approval      Alerts
```

### Pipeline Template (GitHub Actions)

```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  GO_VERSION: '1.21'
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  # Stage 1: Code Quality
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Go
        uses: actions/setup-go@v4
        with:
          go-version: ${{ env.GO_VERSION }}
      
      - name: Run golangci-lint
        uses: golangci/golangci-lint-action@v3
        with:
          version: latest

  # Stage 2: Build & Test
  test:
    runs-on: ubuntu-latest
    needs: lint
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Go
        uses: actions/setup-go@v4
        with:
          go-version: ${{ env.GO_VERSION }}
      
      - name: Run tests
        run: |
          go test -v -race -coverprofile=coverage.out ./...
          go tool cover -func=coverage.out
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          file: ./coverage.out

  # Stage 3: Security Scan
  security:
    runs-on: ubuntu-latest
    needs: lint
    steps:
      - uses: actions/checkout@v4
      
      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          scan-ref: '.'
          severity: 'CRITICAL,HIGH'

  # Stage 4: Build & Push Image
  build:
    runs-on: ubuntu-latest
    needs: [test, security]
    if: github.event_name == 'push'
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
      
      - name: Log in to registry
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
            type=sha,prefix=
            type=ref,event=branch
      
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  # Stage 5: Deploy to Staging
  deploy-staging:
    runs-on: ubuntu-latest
    needs: build
    if: github.ref == 'refs/heads/develop'
    environment: staging
    steps:
      - name: Deploy to staging
        run: |
          # Deployment commands here

  # Stage 6: Deploy to Production
  deploy-production:
    runs-on: ubuntu-latest
    needs: build
    if: github.ref == 'refs/heads/main'
    environment: production
    steps:
      - name: Deploy to production
        run: |
          # Deployment commands here
```

### Pipeline Template (GitLab CI)

```yaml
# .gitlab-ci.yml
stages:
  - lint
  - test
  - security
  - build
  - deploy

variables:
  GO_VERSION: "1.21"
  DOCKER_IMAGE: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA

# Lint Stage
lint:
  stage: lint
  image: golangci/golangci-lint:latest
  script:
    - golangci-lint run --timeout 5m

# Test Stage
test:
  stage: test
  image: golang:${GO_VERSION}
  script:
    - go test -v -race -coverprofile=coverage.out ./...
    - go tool cover -func=coverage.out
  coverage: '/total:\s+\(statements\)\s+(\d+.\d+)%/'
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage.out

# Security Stage
security:
  stage: security
  image: aquasec/trivy:latest
  script:
    - trivy fs --exit-code 1 --severity HIGH,CRITICAL .

# Build Stage
build:
  stage: build
  image: docker:latest
  services:
    - docker:dind
  script:
    - docker build -t $DOCKER_IMAGE .
    - docker push $DOCKER_IMAGE
  only:
    - main
    - develop

# Deploy Staging
deploy_staging:
  stage: deploy
  environment:
    name: staging
    url: https://staging.example.com
  script:
    - echo "Deploying to staging"
  only:
    - develop

# Deploy Production
deploy_production:
  stage: deploy
  environment:
    name: production
    url: https://example.com
  script:
    - echo "Deploying to production"
  when: manual
  only:
    - main
```

---

## Dockerfile Best Practices

### Multi-Stage Dockerfile (Go)

```dockerfile
# Build stage
FROM golang:1.21-alpine AS builder

# Install dependencies
RUN apk add --no-cache git ca-certificates tzdata

# Set working directory
WORKDIR /app

# Copy go mod files first (cache dependencies)
COPY go.mod go.sum ./
RUN go mod download

# Copy source code
COPY . .

# Build with optimizations
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
    go build -ldflags="-w -s" -o /app/server ./cmd/server

# Final stage
FROM scratch

# Copy certificates for HTTPS
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY --from=builder /usr/share/zoneinfo /usr/share/zoneinfo

# Copy binary
COPY --from=builder /app/server /server

# Copy config if needed
COPY --from=builder /app/configs /configs

# Non-root user (security)
USER 1000:1000

# Expose port
EXPOSE 8080

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD ["/server", "health"]

# Run
ENTRYPOINT ["/server"]
```

### Dockerfile Security Checklist

```markdown
## Dockerfile Security

- [ ] Use specific image tags (not `latest`)
- [ ] Use minimal base images (alpine, distroless, scratch)
- [ ] Run as non-root user
- [ ] Don't store secrets in image
- [ ] Use multi-stage builds
- [ ] Scan images for vulnerabilities
- [ ] Set appropriate file permissions
- [ ] Use .dockerignore
```

### .dockerignore

```
# .dockerignore
.git
.gitignore
.github
.vscode
.idea

# Build artifacts
bin/
dist/
*.exe

# Test files
*_test.go
coverage.out

# Documentation
*.md
docs/

# Local config
.env
.env.local
*.local.yml

# Docker
Dockerfile*
docker-compose*
```

---

## Infrastructure as Code

### Terraform Project Structure

```
terraform/
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── terraform.tfvars
│   ├── staging/
│   │   └── ...
│   └── prod/
│       └── ...
├── modules/
│   ├── vpc/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── ecs/
│   │   └── ...
│   └── rds/
│       └── ...
└── global/
    └── s3-backend/
        └── main.tf
```

### Terraform Module Template

```hcl
# modules/service/main.tf

terraform {
  required_version = ">= 1.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

# Variables
variable "name" {
  description = "Service name"
  type        = string
}

variable "environment" {
  description = "Environment (dev/staging/prod)"
  type        = string
}

variable "container_image" {
  description = "Docker image to deploy"
  type        = string
}

variable "container_port" {
  description = "Container port"
  type        = number
  default     = 8080
}

# Local values
locals {
  full_name = "${var.name}-${var.environment}"
  tags = {
    Name        = local.full_name
    Environment = var.environment
    ManagedBy   = "terraform"
  }
}

# Resources
resource "aws_ecs_service" "main" {
  name            = local.full_name
  cluster         = var.cluster_id
  task_definition = aws_ecs_task_definition.main.arn
  desired_count   = var.desired_count

  deployment_configuration {
    maximum_percent         = 200
    minimum_healthy_percent = 100
  }

  tags = local.tags
}

# Outputs
output "service_name" {
  description = "ECS service name"
  value       = aws_ecs_service.main.name
}
```

### Environment Configuration

```hcl
# environments/prod/main.tf

terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}

provider "aws" {
  region = var.aws_region

  default_tags {
    tags = {
      Environment = "production"
      Project     = "my-project"
      ManagedBy   = "terraform"
    }
  }
}

module "service" {
  source = "../../modules/service"

  name            = "my-service"
  environment     = "prod"
  container_image = var.container_image
  desired_count   = 3
}
```

---

## Deployment Strategies

### Blue-Green Deployment

```markdown
## Blue-Green Deployment

### Concept
```
┌─────────────────────────────────────────────┐
│              Load Balancer                   │
│         (Traffic Router)                     │
└─────────────────┬───────────────────────────┘
                  │
        ┌─────────┴─────────┐
        │                   │
        ▼                   ▼
┌───────────────┐   ┌───────────────┐
│  Blue (Live)  │   │ Green (New)   │
│  Version 1.0  │   │ Version 1.1   │
│   100% ────────┼───► 0%           │
└───────────────┘   └───────────────┘
```

### Steps
1. Deploy new version to Green environment
2. Run smoke tests on Green
3. Switch traffic from Blue to Green
4. Monitor for issues
5. If issues: switch back to Blue
6. If stable: decommission Blue (or keep as rollback)

### Benefits
- Zero downtime
- Easy rollback
- Full testing before switch
```

### Canary Deployment

```markdown
## Canary Deployment

### Concept
```
┌─────────────────────────────────────────────┐
│              Load Balancer                   │
│         (Traffic Splitter)                   │
└─────────────────┬───────────────────────────┘
                  │
        ┌─────────┴─────────┐
        │ 90%           10% │
        ▼                   ▼
┌───────────────┐   ┌───────────────┐
│   Stable      │   │   Canary      │
│  Version 1.0  │   │  Version 1.1  │
└───────────────┘   └───────────────┘
```

### Steps
1. Deploy new version to small subset (canary)
2. Route small % of traffic to canary
3. Monitor metrics (errors, latency)
4. Gradually increase canary traffic
5. If metrics degrade: roll back
6. If stable: promote to 100%

### Traffic Progression
- 1% → 5% → 10% → 25% → 50% → 100%
```

### Rolling Deployment

```markdown
## Rolling Deployment

### Concept
```
Time →

Instance 1: [v1.0] → [updating] → [v1.1]
Instance 2: [v1.0] ───────────→ [updating] → [v1.1]
Instance 3: [v1.0] ─────────────────────→ [updating] → [v1.1]
```

### Configuration (Kubernetes)
```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%        # Extra pods during update
      maxUnavailable: 25%  # Pods that can be down
```
```

---

## Kubernetes Manifests

### Deployment

```yaml
# k8s/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-service
  labels:
    app: my-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-service
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: my-service
    spec:
      containers:
        - name: my-service
          image: myregistry/my-service:latest
          ports:
            - containerPort: 8080
          env:
            - name: DB_HOST
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: host
          resources:
            requests:
              memory: "128Mi"
              cpu: "100m"
            limits:
              memory: "256Mi"
              cpu: "500m"
          livenessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 15
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /ready
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 5
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                topologyKey: kubernetes.io/hostname
```

### Service

```yaml
# k8s/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app: my-service
  ports:
    - port: 80
      targetPort: 8080
  type: ClusterIP
```

### HorizontalPodAutoscaler

```yaml
# k8s/hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-service
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-service
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
```

---

## Monitoring & Observability

### Metrics to Monitor

```markdown
## Key Metrics

### The Four Golden Signals
1. **Latency**: Time to serve requests
   - p50, p95, p99 response times
   
2. **Traffic**: Demand on system
   - Requests per second
   - Active connections
   
3. **Errors**: Failed requests
   - Error rate (%)
   - Error types breakdown
   
4. **Saturation**: System fullness
   - CPU utilization
   - Memory utilization
   - Queue depth

### Service Level Indicators (SLIs)
- Availability: % of successful requests
- Latency: % of requests < threshold
- Throughput: requests per second

### Service Level Objectives (SLOs)
- Availability: 99.9%
- Latency: 95% of requests < 200ms
- Error rate: < 0.1%
```

### Prometheus Metrics (Go)

```go
package metrics

import (
    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promauto"
)

var (
    // Counter
    RequestsTotal = promauto.NewCounterVec(
        prometheus.CounterOpts{
            Name: "http_requests_total",
            Help: "Total number of HTTP requests",
        },
        []string{"method", "endpoint", "status"},
    )

    // Histogram
    RequestDuration = promauto.NewHistogramVec(
        prometheus.HistogramOpts{
            Name:    "http_request_duration_seconds",
            Help:    "HTTP request duration in seconds",
            Buckets: prometheus.DefBuckets,
        },
        []string{"method", "endpoint"},
    )

    // Gauge
    ActiveConnections = promauto.NewGauge(
        prometheus.GaugeOpts{
            Name: "active_connections",
            Help: "Number of active connections",
        },
    )
)

// Usage in middleware
func MetricsMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        
        wrapped := &responseWriter{ResponseWriter: w, statusCode: 200}
        next.ServeHTTP(wrapped, r)
        
        duration := time.Since(start).Seconds()
        
        RequestsTotal.WithLabelValues(
            r.Method, 
            r.URL.Path, 
            strconv.Itoa(wrapped.statusCode),
        ).Inc()
        
        RequestDuration.WithLabelValues(
            r.Method, 
            r.URL.Path,
        ).Observe(duration)
    })
}
```

### Alerting Rules

```yaml
# prometheus/alerts.yml
groups:
  - name: service-alerts
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m])) 
          / sum(rate(http_requests_total[5m])) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High error rate detected"
          description: "Error rate is {{ $value | humanizePercentage }}"

      - alert: HighLatency
        expr: |
          histogram_quantile(0.95, 
            sum(rate(http_request_duration_seconds_bucket[5m])) by (le)
          ) > 0.5
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High latency detected"
          description: "95th percentile latency is {{ $value }}s"

      - alert: ServiceDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Service is down"
          description: "{{ $labels.instance }} has been down for more than 1 minute"
```

---

## Security Practices

### Secrets Management

```markdown
## Secrets Best Practices

### DO
- Use secrets manager (Vault, AWS Secrets Manager)
- Rotate secrets regularly
- Use short-lived credentials
- Audit secret access
- Encrypt secrets at rest

### DON'T
- Commit secrets to git
- Log secrets
- Pass secrets in URLs
- Share secrets between environments
- Use default credentials
```

### Security Scanning Pipeline

```yaml
# Security scanning stage
security-scan:
  stage: security
  parallel:
    matrix:
      - SCAN_TYPE: [sast, dependency, container, secrets]
  script:
    - |
      case $SCAN_TYPE in
        sast)
          # Static Application Security Testing
          semgrep --config=auto .
          ;;
        dependency)
          # Dependency vulnerability scanning
          trivy fs --scanners vuln .
          ;;
        container)
          # Container image scanning
          trivy image $DOCKER_IMAGE
          ;;
        secrets)
          # Secret detection
          gitleaks detect --source . --verbose
          ;;
      esac
```

---

## Operational Checklist

### Pre-Deployment Checklist

```markdown
## Pre-Deployment

### Code
- [ ] All tests passing
- [ ] Code reviewed and approved
- [ ] No critical security vulnerabilities
- [ ] Feature flags configured

### Infrastructure
- [ ] Resources provisioned
- [ ] Secrets configured
- [ ] Network/firewall rules set
- [ ] SSL certificates valid

### Monitoring
- [ ] Dashboards ready
- [ ] Alerts configured
- [ ] Log aggregation working

### Rollback
- [ ] Rollback procedure documented
- [ ] Previous version available
- [ ] Database migration reversible

### Communication
- [ ] Team notified
- [ ] Change window scheduled
- [ ] Stakeholders informed
```

### Post-Deployment Checklist

```markdown
## Post-Deployment

### Immediate (0-15 min)
- [ ] Deployment completed successfully
- [ ] Health checks passing
- [ ] No error spikes
- [ ] Basic functionality verified

### Short-term (15-60 min)
- [ ] Error rates normal
- [ ] Latency normal
- [ ] No customer complaints
- [ ] Logs look healthy

### Extended (1-24 hours)
- [ ] Resource usage stable
- [ ] No memory leaks
- [ ] Performance baseline maintained
- [ ] Close deployment ticket
```

---

## Claude Instructions for DevOps

When helping with DevOps tasks:

1. **Security first** - always consider security implications
2. **Automate everything** - manual steps are error-prone
3. **Keep it simple** - complexity breeds failures
4. **Document runbooks** - operations need clear procedures
5. **Plan for failure** - design for resilience
6. **Monitor everything** - you can't fix what you can't see
7. **Version control all config** - infrastructure as code
8. **Test in staging** - never deploy untested to production
9. **Have rollback plans** - every deployment needs an exit strategy
10. **Consider blast radius** - limit impact of failures

### DevOps Request Format

```markdown
## DevOps Request

**Task**: [What needs to be done]
**Environment**: [Target environment]
**Platform**: [Cloud/tools being used]
**Current State**: [What exists now]
**Desired State**: [What should exist after]
**Constraints**: [Any limitations]
**Timeline**: [When this is needed]
```

---

*Use this framework for all DevOps, CI/CD, and infrastructure tasks.*
