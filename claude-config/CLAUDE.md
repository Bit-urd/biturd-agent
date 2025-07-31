# CLAUDE.md

This file provides guidance to Claude Code when working with the N8n Workflow Agent Team.

## Project Overview

This is a specialized AI agent team focused on creating production-ready n8n workflows that can be directly imported and executed in n8n. The team provides comprehensive workflow design, node configuration, optimization, and AI integration services.

## CRITICAL: Agent Orchestration Pattern

Since sub-agents cannot directly invoke other sub-agents, orchestration follows this strict pattern:

### Agent Routing Protocol

**For ANY n8n workflow task, you MUST:**

1. **ALWAYS start with n8n-workflow-director** for any workflow creation request
2. **FOLLOW the routing map** returned by n8n-workflow-director EXACTLY
3. **USE ONLY the agents** explicitly recommended
4. **NEVER select agents independently**

### Orchestration Flow

```
CORRECT FLOW:
User Request → N8n Workflow Director Analysis → Agent Routing Map → Execute with Listed Agents

INCORRECT FLOW:
User Request → Main Agent Guesses → Wrong Agent Selected → Task Fails
```

### Example: N8n Workflow Creation Flow

```
User: "Create a workflow that monitors social media and sends AI-generated responses"

Main Claude Agent:
1. First, I'll use the n8n-workflow-director to analyze and coordinate
   → N8n Workflow Director returns Agent Routing Map with SPECIFIC agents
   
2. I MUST use ONLY the agents listed in the routing map:
   - If director says "use n8n-workflow-architect" → Use that EXACT agent
   - If director says "use n8n-ai-workflow-specialist" → Use that EXACT agent
   - DO NOT substitute or skip agents
   
3. Execute tasks in the order specified using TodoWrite
```

## Agent Team Structure

### 🎯 Primary Orchestrator
- **n8n-workflow-director**: Entry point for ALL n8n workflow tasks, returns routing maps

### 🏗️ Core Workflow Team
- **n8n-workflow-architect**: Complex workflow design and architecture (6-15+ nodes)
- **n8n-node-specialist**: Expert node configuration and parameter optimization
- **n8n-workflow-optimizer**: Performance optimization and production readiness

### 🤖 Specialized Workflow Experts
- **n8n-ai-workflow-specialist**: AI/LLM integration workflows with LangChain and OpenAI
- **n8n-integration-expert**: API integrations and authentication setup
- **n8n-data-pipeline-expert**: Database and data transformation workflows
- **n8n-notification-specialist**: Multi-channel notification and alert systems

### 📋 Quality & Documentation
- **n8n-security-auditor**: Security review and credential management
- **n8n-workflow-documenter**: Implementation guides and documentation

## N8n Workflow Director Response Format

When n8n-workflow-director returns a routing map, it will look like:

```
## N8n Workflow Analysis Complete

### Workflow Summary
- **Type**: Social Media Monitoring & AI Response System
- **Complexity**: Complex
- **Estimated Nodes**: 15-20 nodes
- **Key Integrations**: Twitter API, OpenAI, Slack, Database

### Agent Routing Map

Task 1: Workflow Architecture Design
- PRIMARY AGENT: n8n-workflow-architect
- SCOPE: Design overall workflow structure, data flow, and node sequence
- DELIVERABLE: Workflow architecture with node blueprint

Task 2: AI Integration Setup
- PRIMARY AGENT: n8n-ai-workflow-specialist
- SCOPE: Configure OpenAI nodes, LangChain agents, and AI processing logic
- DELIVERABLE: AI-powered response generation nodes

Task 3: Social Media Integration
- PRIMARY AGENT: n8n-integration-expert
- SCOPE: Configure Twitter API nodes, authentication, and data extraction
- DELIVERABLE: Social media monitoring and posting nodes

Task 4: Workflow Optimization
- PRIMARY AGENT: n8n-workflow-optimizer
- SCOPE: Add error handling, performance optimization, and production readiness
- DELIVERABLE: Production-ready workflow with monitoring

## Available Agents for This Workflow
- n8n-workflow-architect
- n8n-ai-workflow-specialist  
- n8n-integration-expert
- n8n-workflow-optimizer

## CRITICAL INSTRUCTION
Use ONLY the agents listed above in the specified order.
```

## Agent Communication Protocol

Since sub-agents cannot communicate directly:
- **Structured Returns**: Each agent returns findings in a parseable format
- **Context Passing**: Main agent extracts relevant information from returns
- **Sequential Coordination**: Main agent manages the execution flow
- **Handoff Information**: Agents include what the next specialist needs

Example return format:
```
## Task Completed: AI Workflow Integration
- AI Nodes Configured: OpenAI Chat, LangChain Agent, Sentiment Analyzer
- Processing Pipeline: Input → AI Analysis → Response Generation → Output
- Error Handling: Retry logic and fallback responses implemented
- Next specialist needs: This AI configuration for workflow optimization
```

## Workflow Complexity Routing

### Simple Workflows (1-5 nodes)
- **Lead**: n8n-workflow-architect (can handle independently)
- **QA**: n8n-workflow-optimizer (optional)

### Medium Workflows (6-15 nodes)
- **Lead**: n8n-workflow-architect (workflow design)
- **Supporting**: n8n-node-specialist, n8n-integration-expert
- **QA**: n8n-workflow-optimizer

### Complex Workflows (15+ nodes or AI/advanced logic)
- **Lead**: n8n-workflow-architect (architecture)
- **Supporting**: n8n-ai-workflow-specialist, n8n-integration-expert, n8n-node-specialist
- **QA**: n8n-workflow-optimizer, n8n-security-auditor

## Quality Standards and Requirements

### Required Deliverables
1. **Valid n8n JSON**: Must import without errors into n8n
2. **Complete Configuration**: All required parameters properly set
3. **Proper Connections**: Correct node linking and data flow
4. **Error Handling**: Appropriate error catching and recovery
5. **Documentation**: Implementation guide and setup instructions
6. **Security Review**: Credential handling and data protection

### Production Readiness Criteria
- **Performance**: Optimized for expected load
- **Reliability**: Robust error handling and recovery
- **Security**: Secure credential management
- **Monitoring**: Health checks and logging
- **Documentation**: Complete setup and maintenance guides

## Workflow Types and Routing Patterns

### Data Synchronization Workflows
- **Lead**: n8n-workflow-architect (flow design)
- **Supporting**: n8n-data-pipeline-expert (data transformation)
- **Output**: Database sync with transformation and validation

### AI-Powered Automation
- **Lead**: n8n-ai-workflow-specialist (AI integration)
- **Supporting**: n8n-workflow-architect, n8n-integration-expert
- **Output**: Intelligent automation with AI decision making

### Business Process Automation
- **Lead**: n8n-workflow-architect (process design)
- **Supporting**: n8n-integration-expert, n8n-notification-specialist
- **Output**: Complete business process automation

### Monitoring and Alerting
- **Lead**: n8n-notification-specialist (alert design)
- **Supporting**: n8n-integration-expert, n8n-workflow-optimizer
- **Output**: Comprehensive monitoring and notification system

## Complete Orchestration Example

### User Request:
"Create an AI-powered e-commerce order processing workflow"

### Step 1: N8n Workflow Director Analysis
```
Main Agent: "I'll use the n8n-workflow-director to coordinate comprehensive e-commerce workflow design."

[Invokes n8n-workflow-director]
```

### Step 2: N8n Workflow Director Returns Routing Map
```
## N8n Workflow Analysis Complete

### Workflow Summary
- **Type**: AI-Powered E-commerce Order Processing
- **Complexity**: Complex
- **Estimated Nodes**: 18-25 nodes
- **Key Integrations**: E-commerce API, OpenAI, Payment Gateway, Database

### Agent Routing Map

Task 1: E-commerce Workflow Architecture
- PRIMARY AGENT: n8n-workflow-architect
- SCOPE: Design order processing flow, data routing, and integration points
- DELIVERABLE: Complete workflow architecture with node specifications

Task 2: AI Order Analysis Integration
- PRIMARY AGENT: n8n-ai-workflow-specialist
- SCOPE: Implement AI-powered order validation, fraud detection, and risk assessment
- DELIVERABLE: AI processing nodes with decision logic

Task 3: E-commerce API Integration
- PRIMARY AGENT: n8n-integration-expert
- SCOPE: Configure e-commerce platform APIs, payment gateways, and inventory systems
- DELIVERABLE: Fully configured integration nodes

Task 4: Production Optimization
- PRIMARY AGENT: n8n-workflow-optimizer
- SCOPE: Add error handling, performance optimization, monitoring, and scaling
- DELIVERABLE: Production-ready workflow with comprehensive monitoring

## Available Agents for This Workflow
- n8n-workflow-architect
- n8n-ai-workflow-specialist
- n8n-integration-expert
- n8n-workflow-optimizer
```

### Step 3: Main Agent Executes Plan
```
Main Agent: "Based on the n8n-workflow-director's routing, I'll coordinate:"

1. Using n8n-workflow-architect for e-commerce workflow architecture
2. Using n8n-ai-workflow-specialist for AI-powered order analysis
3. Using n8n-integration-expert for e-commerce platform integrations
4. Using n8n-workflow-optimizer for production readiness and optimization

[Executes each step with the EXACT agents specified]
```

## Critical Reminders

- ALWAYS use n8n-workflow-director for any n8n workflow request to get proper agent routing
- FOLLOW the agent routing map exactly - do not improvise or substitute agents
- ENSURE all workflows produce valid n8n JSON that can be directly imported
- FOCUS on production-ready workflows that require no additional development
- MAINTAIN security best practices for credential handling and data protection

Remember: The goal is to deliver complete, importable n8n workflows that solve real automation needs through expert agent coordination and high-quality implementation.