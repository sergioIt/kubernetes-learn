# Kubernetes & Golang Learning Path
## From PHP Developer to Kubernetes Operator Developer

**Goal:** Build a Tekton Interceptor in Golang for Kubernetes

**Background:** 12 years PHP development experience
**Target:** Architecture/DevOps role with distributed systems expertise
**Timeline:** 3 months for solid foundation

## Learning Phases

1. [Phase 1: Local Kubernetes Environment](phase-1-local-k8s-environment.md) (Week 1-2)
2. [Phase 2: Kubernetes Fundamentals](phase-2-kubernetes-fundamentals.md) (Week 2-4)
3. [Phase 3: Golang Essentials](phase-3-golang-essentials.md) (Week 3-6, parallel with K8s)
4. [Phase 4: Kubernetes Extension Mechanisms](phase-4-k8s-extension-mechanisms.md) (Week 5-7)
5. [Phase 5: Kubernetes Operators](phase-5-kubernetes-operators.md) (Week 7-9)
6. [Phase 6: Tekton Deep Dive](phase-6-tekton-deep-dive.md) (Week 9-11)
7. [Phase 7: Build Your Tekton Interceptor](phase-7-build-interceptor.md) (Week 11-13)

## Quick Start

```bash
# Start with Phase 1 - Install minikube
cd phase-1-local-k8s-environment.md

# Follow the phases sequentially
# Each phase builds on the previous one
```

## Resources

See [resources.md](resources.md) for:
- Books
- Online courses
- Practice projects
- Community links

## Timeline

See [timeline.md](timeline.md) for detailed week-by-week breakdown.

## Progress Tracking

- [ ] Phase 1: Local Kubernetes Environment
- [ ] Phase 2: Kubernetes Fundamentals
- [ ] Phase 3: Golang Essentials
- [ ] Phase 4: Kubernetes Extension Mechanisms
- [ ] Phase 5: Kubernetes Operators
- [ ] Phase 6: Tekton Deep Dive
- [ ] Phase 7: Build Your Tekton Interceptor

## Tips for PHP Developers

### Mindset Shifts
- **Static vs Dynamic Typing:** Go is statically typed, caught at compile time
- **Compilation:** Go compiles to binary, no runtime interpreter
- **Error Handling:** Explicit error returns, no exceptions
- **Concurrency:** Built-in goroutines, different from PHP's process model

### Architecture Parallels
- PHP Event Listeners → Kubernetes Controllers/Operators
- PHP Cron Jobs → Kubernetes CronJobs or Tekton Pipelines
- PHP Service Layer → Microservices in Kubernetes
- Phalcon DI → Go Dependency Injection patterns

### Learning Strategy
1. Start small - don't try to learn everything at once
2. Build simple examples for each concept
3. Take breaks when frustrated
4. Join communities (Kubernetes Slack, Tekton Slack, Go Forum)
5. Build practice projects as you learn

---

**Last Updated:** 2025-11-29
**Next Review:** After completing Phase 1
