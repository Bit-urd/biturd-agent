# CLAUDE.md

This file provides guidance to Claude Code when working with the Internet Product Development Agent Team.

## Project Philosophy

**Simplicity First**: Focus on maintainability and functionality over performance optimization.

## CRITICAL: Agent Orchestration Pattern

Since sub-agents cannot directly invoke other sub-agents, orchestration follows this strict pattern:

### Agent Routing Protocol

**For ANY product development task, you MUST:**

1. **ALWAYS start with project-commander** for any multi-step task
2. **FOLLOW the routing map** returned by project-commander EXACTLY
3. **USE ONLY the agents** explicitly recommended
4. **NEVER select agents independently**

### Orchestration Flow

```
CORRECT FLOW:
User Request → Project Commander Analysis → Agent Routing Map → Execute with Listed Agents

INCORRECT FLOW:
User Request → Main Agent Guesses → Wrong Agent Selected → Task Fails
```

### Example: Product Development Flow

```
User: "Build a user authentication system"

Main Claude Agent:
1. First, I'll use the project-commander to analyze and coordinate
   → Project Commander returns Agent Routing Map with SPECIFIC agents
   
2. I MUST use ONLY the agents listed in the routing map:
   - If commander says "use product-manager" → Use that EXACT agent
   - If commander says "use fullstack-developer" → Use that EXACT agent
   - DO NOT substitute or skip agents
   
3. Execute tasks in the order specified using TodoWrite
```

## Agent Team Structure

### 🎯 Primary Orchestrator
- **project-commander**: Entry point for ALL product tasks, returns routing maps

### 📱 Product Team
- **product-manager**: Product planning, roadmap, and specifications

### 💻 Development Team
- **fullstack-developer**: Python/FastAPI/MongoDB implementation
- **simple-devops**: Deployment and infrastructure

### 📈 Operations Team
- **operations-manager**: Growth, analytics, and user operations

## Project Commander Response Format

When project-commander returns a routing map, it will look like:

```
## Agent Routing Map

Task 1: Product Planning
- PRIMARY AGENT: product-manager
- DELIVERABLE: User stories and MVP specification

Task 2: Technical Implementation
- PRIMARY AGENT: fullstack-developer
- DELIVERABLE: Working application code

Task 3: Deployment Setup
- PRIMARY AGENT: simple-devops
- DELIVERABLE: Deployed application

Task 4: Launch Operations
- PRIMARY AGENT: operations-manager
- DELIVERABLE: Launch plan and metrics

## Available Agents for This Project
- product-manager
- fullstack-developer
- simple-devops
- operations-manager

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
## Task Completed: Product Specification
- User Stories: 5 stories defined
- MVP Scope: Login, Dashboard, Profile
- Next specialist needs: These specifications for implementation
```

## Technical Preferences

### Default Stack (When User Has No Existing Project)
- **Language**: Python (avoid async where possible)
- **Web Framework**: FastAPI (use synchronous endpoints)
- **Database**: MongoDB (document-based, flexible schema)
- **Frontend**: Server-side rendering or simple HTML/CSS/JS
- **Architecture**: Monolithic, NOT microservices
- **Deployment**: Single server deployment preferred

### Key Principles
1. **Respect Existing Stack**: If user has an existing project, ALWAYS follow their technology choices
2. **Avoid Over-engineering**: Choose simple solutions over complex ones
3. **WebSocket First**: When polling third-party APIs, use WebSocket if available
4. **Minimal Dependencies**: Keep the project as lean as possible

## API Debugging Protocol

When encountering API errors:
1. First attempt to fix based on error message
2. If error persists, use `context7` MCP tool to query the API documentation
3. Verify request format, headers, and authentication
4. Test with minimal example before full implementation

## Complete Orchestration Example

### User Request:
"I want to build a task management application"

### Step 1: Project Commander Analysis
```
Main Agent: "I'll use the project-commander to analyze this request and coordinate development."

[Invokes project-commander]
```

### Step 2: Project Commander Returns Routing Map
```
## Agent Routing Map

Task 1: Product Definition
- PRIMARY AGENT: product-manager
- ACTIONS: Define MVP features, user stories, success metrics

Task 2: Technical Implementation  
- PRIMARY AGENT: fullstack-developer
- ACTIONS: Build FastAPI backend, MongoDB schema, simple frontend

Task 3: Deployment
- PRIMARY AGENT: simple-devops
- ACTIONS: Server setup, deployment scripts, monitoring

Task 4: Launch & Growth
- PRIMARY AGENT: operations-manager
- ACTIONS: Launch plan, user onboarding, analytics

## Execution Order
1. ✓ Product planning with product-manager
2. ✓ Implementation with fullstack-developer
3. ✓ Deployment with simple-devops
4. ✓ Operations with operations-manager
```

### Step 3: Main Agent Executes Plan
```
Main Agent: "Based on the project-commander's routing, I'll now coordinate:"

1. Using product-manager for MVP specification
2. Using fullstack-developer for implementation
3. Using simple-devops for deployment
4. Using operations-manager for launch

[Executes each step with the EXACT agents specified]
```

## Critical Reminders

- ALWAYS use project-commander for multi-step tasks to get proper agent routing
- FOLLOW the agent routing map exactly - do not improvise
- RESPECT the simplicity philosophy - avoid complex solutions
- TRUST each agent's expertise in their domain

Remember: The goal is to build maintainable, functional products that solve real problems, not to showcase technical complexity.