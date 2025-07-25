# 🚀 Agent Usage Guide

## 🎯 **Quick Start**

This guide provides practical examples and usage patterns for Claude-Flow's 64-agent system.

## 📋 **Basic Agent Commands**

### **Single Agent Usage**
```bash
# Basic agent invocation
claude-flow agent use <agent-name> "<task-description>"

# Examples
claude-flow agent use coder "implement user authentication with JWT"
claude-flow agent use reviewer "review security vulnerabilities in auth module"
claude-flow agent use tester "create unit tests for payment processing"
```

### **Multi-Agent Coordination**
```bash
# Deploy multiple agents concurrently
claude-flow swarm "<objective>" --agents agent1,agent2,agent3

# Example: Full-stack development
claude-flow swarm "build e-commerce platform" --agents system-architect,backend-dev,mobile-dev,tester,reviewer
```

## 🏗️ **Agent Categories & Usage**

### **1. Core Development Agents**

#### **Essential Development Workflow**
```bash
# Research → Plan → Code → Test → Review
Task("Research market requirements", "analyze competitor APIs and user needs", "researcher")
Task("Plan system architecture", "design scalable microservices architecture", "planner")
Task("Implement core features", "build user management and payment systems", "coder")
Task("Create comprehensive tests", "unit and integration tests with 90% coverage", "tester")
Task("Review code quality", "security audit and performance optimization", "reviewer")
```

#### **Individual Agent Usage**
```bash
# Researcher - Information gathering
claude-flow agent use researcher "analyze modern authentication patterns and security best practices"

# Planner - Strategic planning  
claude-flow agent use planner "create development roadmap for multi-tenant SaaS application"

# Coder - Implementation
claude-flow agent use coder "implement RESTful API with Express.js and PostgreSQL"

# Tester - Testing
claude-flow agent use tester "create Jest unit tests for user service with mocking"

# Reviewer - Code review
claude-flow agent use reviewer "security audit of authentication middleware and JWT handling"
```

### **2. Swarm Coordination Agents**

#### **Hierarchical Coordination**
Best for: Large projects, clear structure, centralized control
```bash
# Initialize hierarchical swarm
claude-flow hive-mind spawn "enterprise CRM system" --coordinator hierarchical-coordinator

# Usage pattern
Task("Coordinate development phases", "manage 10+ developers across 5 teams", "hierarchical-coordinator")
Task("Implement user module", "authentication, profiles, permissions", "backend-dev")
Task("Implement sales module", "leads, opportunities, pipeline", "backend-dev")
Task("Mobile app development", "iOS and Android native apps", "mobile-dev")
```

#### **Mesh Network Coordination**
Best for: High availability, fault tolerance, distributed teams
```bash
# Initialize mesh network
claude-flow hive-mind spawn "distributed payment system" --coordinator mesh-coordinator

# Usage pattern
Task("Peer-to-peer coordination", "fault-tolerant payment processing", "mesh-coordinator")
Task("Payment gateway integration", "Stripe, PayPal, Square APIs", "backend-dev")
Task("Fraud detection service", "ML-based transaction analysis", "ml-developer")
Task("Real-time monitoring", "transaction health and performance", "performance-monitor")
```

#### **Adaptive Coordination**
Best for: Dynamic workloads, optimization-focused projects
```bash
# Initialize adaptive swarm
claude-flow hive-mind spawn "AI-powered analytics platform" --coordinator adaptive-coordinator

# Usage pattern
Task("Dynamic resource allocation", "optimize based on real-time workload", "adaptive-coordinator")
Task("ML model training", "user behavior prediction models", "ml-developer")
Task("API optimization", "auto-scaling REST endpoints", "backend-dev")
Task("Performance tuning", "database and caching optimization", "performance-monitor")
```

### **3. Consensus & Distributed Systems**

#### **Byzantine Fault Tolerance**
Best for: Critical systems, security-focused applications
```bash
# Deploy Byzantine consensus for financial system
Task("Byzantine fault tolerance", "handle up to 33% malicious nodes", "byzantine-coordinator")
Task("Secure transaction processing", "cryptographic validation", "security-manager")
Task("Performance monitoring", "consensus latency and throughput", "performance-benchmarker")
```

#### **Raft Consensus**
Best for: Distributed databases, leader election scenarios
```bash
# Deploy Raft for distributed database
Task("Leader election coordination", "manage database cluster leadership", "raft-manager")
Task("Log replication", "ensure data consistency across nodes", "crdt-synchronizer")
Task("Quorum management", "dynamic membership and voting", "quorum-manager")
```

### **4. GitHub & Repository Management**

#### **Complete GitHub Workflow**
```bash
# Full GitHub automation swarm
Task("PR lifecycle management", "automated reviews and merging", "pr-manager")
Task("Intelligent code review", "multi-agent analysis and feedback", "code-review-swarm")
Task("Issue coordination", "automated triage and assignment", "issue-tracker")
Task("Release orchestration", "coordinated multi-package releases", "release-manager")
Task("CI/CD automation", "optimized GitHub Actions workflows", "workflow-automation")
```

#### **Multi-Repository Management**
```bash
# Cross-repository coordination
Task("Multi-repo synchronization", "coordinate changes across 10+ repos", "multi-repo-swarm")
Task("Repository architecture", "optimize structure and dependencies", "repo-architect")
Task("Sync coordination", "maintain version alignment", "sync-coordinator")
```

### **5. SPARC Methodology Workflow**

#### **Complete TDD Workflow**
```bash
# Full SPARC TDD implementation
Task("Requirements specification", "define user stories and acceptance criteria", "specification")
Task("Algorithm design", "create pseudocode for business logic", "pseudocode")
Task("System architecture", "design scalable component structure", "architecture")
Task("TDD implementation", "red-green-refactor cycle", "sparc-coder")
Task("Mock-driven testing", "London School TDD approach", "tdd-london-swarm")
Task("Iterative refinement", "continuous improvement and optimization", "refinement")
Task("Production validation", "end-to-end testing with real systems", "production-validator")
```

### **6. Performance & Optimization**

#### **Performance Optimization Swarm**
```bash
# Complete performance optimization
Task("Load balancing", "work-stealing algorithms for task distribution", "load-balancer")
Task("Real-time monitoring", "system metrics and bottleneck detection", "performance-monitor")
Task("Topology optimization", "dynamic swarm reconfiguration", "topology-optimizer")
Task("Resource allocation", "ML-powered predictive scaling", "resource-allocator")
Task("Automated benchmarking", "continuous performance validation", "benchmark-suite")
```

## 🎯 **Common Usage Patterns**

### **1. Web Application Development**
```bash
# Full-stack web development swarm
claude-flow swarm "modern web application" \
  --agents system-architect,backend-dev,frontend-dev,api-docs,tester,reviewer,cicd-engineer,production-validator \
  --topology hierarchical \
  --max-agents 8
```

### **2. Microservices Architecture**
```bash
# Microservices development and deployment
claude-flow swarm "microservices platform" \
  --agents system-architect,backend-dev,api-docs,security-manager,performance-monitor,cicd-engineer \
  --topology mesh \
  --distributed
```

### **3. Mobile App Development**
```bash
# Cross-platform mobile development
claude-flow swarm "mobile application" \
  --agents mobile-dev,backend-dev,api-docs,tester,reviewer,performance-monitor \
  --topology adaptive
```

### **4. AI/ML Project**
```bash
# Machine learning project
claude-flow swarm "ML prediction system" \
  --agents ml-developer,backend-dev,data-ml-model,performance-monitor,production-validator \
  --topology hierarchical
```

### **5. DevOps & Infrastructure**
```bash
# Infrastructure automation
claude-flow swarm "CI/CD infrastructure" \
  --agents cicd-engineer,ops-cicd-github,security-manager,performance-monitor,workflow-automation \
  --topology mesh
```

## ⚡ **Advanced Usage Patterns**

### **1. Hive-Mind Intelligence**
```bash
# Collective intelligence coordination
Task("Shared knowledge management", "aggregate insights from all agents", "collective-intelligence-coordinator")
Task("Consensus decision making", "vote on architectural decisions", "consensus-builder")
Task("Distributed memory sync", "share context across swarm", "swarm-memory-manager")
```

### **2. Dynamic Agent Spawning**
```bash
# Intelligent agent selection based on workload
claude-flow hive-mind spawn "adaptive project management" \
  --agents adaptive-coordinator,smart-agent,task-orchestrator \
  --auto-scale \
  --quality-threshold 0.9
```

### **3. Multi-Phase Development**
```bash
# Phase 1: Planning and Architecture
Task("System specification", "define requirements and constraints", "specification")
Task("Architecture design", "create system blueprints", "architecture")
Task("Project planning", "break down tasks and timelines", "planner")

# Phase 2: Implementation
Task("Core development", "implement business logic", "coder")
Task("API development", "create RESTful endpoints", "backend-dev")
Task("Frontend development", "build user interfaces", "mobile-dev")

# Phase 3: Testing and Validation
Task("Unit testing", "TDD with mocks and stubs", "tdd-london-swarm")
Task("Integration testing", "real system validation", "production-validator")
Task("Performance testing", "load and stress testing", "benchmark-suite")

# Phase 4: Deployment and Monitoring
Task("CI/CD setup", "automated deployment pipelines", "cicd-engineer")
Task("Performance monitoring", "real-time system metrics", "performance-monitor")
Task("Security audit", "vulnerability assessment", "security-manager")
```

## 🔧 **Configuration Examples**

### **Agent-Specific Configuration**
```yaml
# Example: Custom coder agent configuration
---
name: custom-coder
type: developer
color: "#2196F3"
description: Full-stack developer with React and Node.js expertise
capabilities:
  - react_development
  - nodejs_api
  - database_design
  - aws_deployment
priority: high
hooks:
  pre: |
    echo "🚀 Starting full-stack development"
    npm install --if-present
  post: |
    echo "✅ Development complete"
    npm test --if-present
---
```

### **Swarm Configuration**
```json
{
  "swarm": {
    "name": "enterprise-development",
    "topology": "hierarchical",
    "max_agents": 12,
    "coordination_strategy": "queen-led",
    "agents": [
      "system-architect",
      "backend-dev",
      "mobile-dev", 
      "security-manager",
      "performance-monitor",
      "tester",
      "reviewer",
      "cicd-engineer"
    ]
  }
}
```

## 📊 **Performance Optimization**

### **Agent Selection Guidelines**
- **Critical Path**: 3-5 agents maximum
- **Complex Features**: 5-8 agents with coordination
- **Large Projects**: 8+ agents with proper hierarchy
- **Real-time Systems**: Mesh topology for fault tolerance

### **Memory Management**
```bash
# Efficient memory coordination
Task("Cross-agent memory", "shared state management", "memory-coordinator")
Task("Distributed memory", "swarm-wide context sharing", "swarm-memory-manager")
Task("Collective intelligence", "aggregated decision making", "collective-intelligence-coordinator")
```

### **Concurrent Execution**
```bash
# Always batch operations in single messages
[Single Message]:
  - Task("Backend API", "implement user management", "backend-dev")
  - Task("Mobile UI", "create user interface", "mobile-dev")  
  - Task("Database", "design user schema", "coder")
  - Task("Tests", "create test suites", "tester")
  - Task("Documentation", "API documentation", "api-docs")
```

## 🎯 **Best Practices**

1. **Start with core agents** for basic functionality
2. **Add coordination agents** for complex workflows
3. **Use specialized agents** for domain-specific tasks
4. **Monitor performance** with dedicated monitoring agents
5. **Validate production readiness** before deployment
6. **Leverage concurrent execution** for maximum performance
7. **Apply appropriate topology** based on project requirements

## 🔗 **Related Documentation**

- **[Agent System Overview](Agent-System-Overview)** - Complete agent reference
- **[Hive-Mind Intelligence](Hive-Mind-Intelligence)** - Collective intelligence patterns
- **[SPARC Methodology](SPARC-Methodology)** - Test-driven development
- **[Performance Optimization](Performance-Optimization)** - System optimization
- **[GitHub Integration](GitHub-Integration)** - Repository automation

---

> 🚀 **Master Agent Coordination**: Use this guide to harness the full power of Claude-Flow's 64-agent ecosystem for enterprise-grade development workflows.