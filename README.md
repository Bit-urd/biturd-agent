# N8n Workflow Agent Team

A specialized Claude Code agent team for creating production-ready n8n workflows that can be directly imported and executed.

## Overview

This agent team consists of specialized AI agents that work together to design, implement, and optimize n8n automation workflows. Users can describe their automation needs in natural language, and the team will generate complete, importable n8n JSON workflows.

## Agent Team Structure

### 🎯 Primary Orchestrator
- **n8n-workflow-director**: Analyzes requirements and coordinates specialist agents

### 🏗️ Core Workflow Team
- **n8n-workflow-architect**: Designs complex workflow architecture
- **n8n-node-specialist**: Expert node configuration and optimization  
- **n8n-workflow-optimizer**: Performance optimization and production readiness

### 🤖 Specialized Experts
- **n8n-ai-workflow-specialist**: AI/LLM integration with LangChain and OpenAI

## How It Works

1. **User Request**: Describe your automation needs in natural language
2. **Director Analysis**: The n8n-workflow-director analyzes and creates a routing plan
3. **Agent Coordination**: Specialist agents work together following the routing plan
4. **Workflow Generation**: Complete n8n JSON workflow ready for import

## Example Usage

```
User: "Create a workflow that monitors social media mentions, analyzes sentiment with AI, and sends notifications"

System Response:
✓ Analyzes requirements with n8n-workflow-director
✓ Designs architecture with n8n-workflow-architect  
✓ Integrates AI analysis with n8n-ai-workflow-specialist
✓ Optimizes for production with n8n-workflow-optimizer
✓ Delivers complete importable n8n JSON workflow
```

## Supported Workflow Types

- **Data Synchronization**: Database sync, API integrations, data transformations
- **AI-Powered Automation**: Content generation, sentiment analysis, intelligent routing
- **Business Process Automation**: Order processing, customer support, notifications
- **Monitoring & Alerting**: System monitoring, threshold alerts, status reporting

## Key Features

- ✅ **Production Ready**: Generates workflows that work out-of-the-box
- ✅ **Direct Import**: Valid n8n JSON format for immediate use
- ✅ **Error Handling**: Comprehensive error handling and retry logic
- ✅ **AI Integration**: Advanced AI workflows with LangChain and OpenAI
- ✅ **Performance Optimized**: Efficient workflows with proper resource management
- ✅ **Security Focused**: Secure credential handling and data protection

## Repository Structure

```
├── claude-config/
│   ├── CLAUDE.md                    # Agent team configuration
│   ├── agents/n8n-workflow/        # Agent definitions
│   │   ├── orchestrators/          # Coordination agents
│   │   ├── core/                   # Core workflow agents
│   │   └── specialized/            # Specialized workflow experts
│   └── template/                   # Example workflows
├── node.json                       # N8n node definitions
└── README.md                       # This file
```

## Getting Started

This agent team is designed to work with Claude Code. Simply describe your automation needs, and the agents will coordinate to deliver a complete n8n workflow.

Example requests:
- "Create a daily report workflow that pulls data from our CRM and emails it to management"
- "Build an AI content moderation workflow for user-generated content"
- "Set up automated customer support ticket routing based on urgency and category"

## Template Examples

See `claude-config/template/complex-ai-workflow-example.json` for an example of a sophisticated AI-powered workflow that this team can generate.

## Contributing

This agent team follows Claude Code agent development patterns. Each agent is defined in Markdown with YAML frontmatter and specific expertise areas.

## License

This project is part of the biturd-agent repository focused on n8n workflow automation.