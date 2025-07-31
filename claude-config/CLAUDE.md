# CLAUDE.md - Market Analysis Agent Team

This file provides guidance to Claude Code when working with the Market Analysis Agent Team - a specialized collection of AI agents that analyze market trends, discover business opportunities, and provide strategic insights.

## Project Overview

The Market Analysis Agent Team is designed to:
- Analyze hot trends from social media platforms (Weibo, Xiaohongshu, Zhihu)
- Identify market demands and business opportunities
- Evaluate feasibility and success probability of ideas
- Provide strategic insights on product, operations, technology, and monetization
- Create theoretical product prototypes and business pathways

## Agent Orchestration Pattern

### CRITICAL: Market Analysis Routing Protocol

**For any market analysis task, you MUST:**

1. **ALWAYS start with market-intelligence-orchestrator** for complex analysis
2. **FOLLOW the agent routing map** exactly as returned
3. **USE ONLY the agents** specified in the routing map
4. **EXECUTE agents sequentially** - sub-agents cannot invoke each other

### Example Workflow

```
User: "Analyze the business opportunity for AI-powered skincare based on recent trends"

Main Claude Agent:
1. Invoke market-intelligence-orchestrator → Get routing map
2. Follow routing map exactly:
   - platform-trend-analyzer → Gather platform data
   - demand-analyst → Analyze market demand
   - opportunity-evaluator → Assess business potential
   - product-strategist → Create product roadmap
```

## Agent Categories

### 1. Orchestrators (`agents/orchestrators/`)
- `market-intelligence-orchestrator`: Coordinates market analysis workflows
- `trend-routing-analyst`: Routes tasks based on data sources and analysis needs

### 2. Core Analysis Agents (`agents/core/`)
- `heat-analyst`: Analyzes trending topics and viral content
- `demand-analyst`: Identifies market demands and user pain points
- `market-analyst`: Evaluates market size, competition, and opportunities
- `data-analyst`: Processes and interprets collected data

### 3. Platform Specialists (`agents/specialized/platform-analyzers/`)
- `weibo-trend-analyzer`: Specializes in Weibo hot searches and trends
- `xiaohongshu-analyst`: Analyzes Xiaohongshu content and user behavior
- `zhihu-insight-extractor`: Extracts insights from Zhihu Q&A and articles
- `multi-platform-aggregator`: Combines insights across platforms

### 4. Opportunity Agents (`agents/opportunity/`)
- `opportunity-evaluator`: Assesses business viability and success probability
- `product-strategist`: Creates product concepts and roadmaps
- `operations-advisor`: Provides operational strategy recommendations
- `tech-feasibility-analyst`: Evaluates technical requirements
- `monetization-strategist`: Designs revenue models

## Communication Protocol

### Agent Return Format
Each agent returns structured findings:

```markdown
## Analysis Complete: [Task Name]
### Key Findings
- Finding 1
- Finding 2

### Data Points
- Metric 1: Value
- Metric 2: Value

### Next Steps
- What the next specialist needs
- Recommended actions
```

## Market Analysis Workflow

### Phase 1: Data Collection
1. Platform specialists gather trending data
2. Multi-platform aggregator combines insights
3. Data analyst processes raw information

### Phase 2: Analysis
1. Heat analyst identifies hot topics
2. Demand analyst finds market gaps
3. Market analyst evaluates opportunities

### Phase 3: Strategy Development
1. Opportunity evaluator assesses viability
2. Product strategist creates concepts
3. Monetization strategist designs business model

## Key Concepts

### Hot Trend Analysis
- Real-time monitoring of social platforms
- Viral content pattern recognition
- Trend lifecycle prediction

### Demand Discovery
- User pain point identification
- Market gap analysis
- Consumer behavior insights

### Opportunity Evaluation Matrix
- Market size assessment
- Competition analysis
- Technical feasibility
- Resource requirements
- Success probability scoring

### Product Prototype Framework
- Core value proposition
- Target user personas
- MVP feature set
- Go-to-market strategy
- Revenue model options

## Tool Access Guidelines

**Data Collection Agents:**
- WebFetch for platform data
- Read/Write for analysis storage

**Analysis Agents:**
- All standard tools for processing
- TodoWrite for task tracking

**Strategy Agents:**
- Write for report generation
- Multi-format export capabilities

## Quality Control Protocol

Every analysis must include:
1. Data source verification
2. Cross-platform validation
3. Feasibility reality check
4. Risk assessment
5. Success metrics definition

## Agent Selection Examples

### Example 1: Quick Trend Check
```
User: "What's trending on Weibo today?"
Route: weibo-trend-analyzer → heat-analyst
```

### Example 2: Full Opportunity Analysis
```
User: "Analyze the market opportunity for sustainable packaging"
Route: market-intelligence-orchestrator → Full workflow
```

### Example 3: Idea Validation
```
User: "Can my idea for AI fitness coaching succeed?"
Route: demand-analyst → market-analyst → opportunity-evaluator → product-strategist
```

## Critical Instructions

1. **Data Accuracy**: Always verify trend data from multiple sources
2. **Realistic Assessment**: Provide honest feasibility evaluations
3. **Actionable Insights**: Every analysis must include concrete next steps
4. **Cultural Context**: Consider local market nuances in analysis
5. **Ethical Considerations**: Flag any potential ethical concerns

## Extension Guidelines

To add new analysis capabilities:
1. Create agent in appropriate category
2. Update orchestrator routing logic
3. Define structured return format
4. Test integration with existing agents

## Performance Optimization

- Cache platform data for 15-minute windows
- Batch similar analyses together
- Prioritize high-impact insights
- Use focused prompts for efficiency

Remember: The goal is to transform raw market data into actionable business intelligence that helps users identify and capitalize on opportunities.