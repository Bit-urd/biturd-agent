# Market Analysis Agent Team Architecture

## System Overview

The Market Analysis Agent Team is designed to analyze trends, discover opportunities, and provide strategic insights for business development. The system follows a hierarchical orchestration pattern where the main Claude agent coordinates specialized sub-agents.

## Agent Hierarchy

```
market-analysis-agents/
├── agents/
│   ├── orchestrators/           # Workflow coordination
│   │   ├── market-intelligence-orchestrator.md
│   │   └── trend-routing-analyst.md
│   ├── core/                   # Analysis specialists
│   │   ├── heat-analyst.md
│   │   ├── demand-analyst.md
│   │   ├── market-analyst.md
│   │   └── data-analyst.md
│   ├── specialized/            # Platform specialists
│   │   └── platform-analyzers/
│   │       ├── weibo-trend-analyzer.md
│   │       ├── xiaohongshu-analyst.md
│   │       ├── zhihu-insight-extractor.md
│   │       └── multi-platform-aggregator.md
│   └── opportunity/            # Business strategy
│       ├── opportunity-evaluator.md
│       ├── product-strategist.md
│       ├── operations-advisor.md
│       ├── tech-feasibility-analyst.md
│       └── monetization-strategist.md
├── docs/
├── examples/
└── CLAUDE.md
```

## Orchestration Flow

### 1. Request Analysis
Main Claude agent receives user request and determines complexity:
- Simple queries → Direct to specialized agent
- Complex analysis → Route through orchestrator

### 2. Orchestrator Coordination
- **market-intelligence-orchestrator**: Comprehensive market analysis
- **trend-routing-analyst**: Platform-specific trend analysis

### 3. Sequential Execution
Main agent follows orchestrator's routing map:
```
User Request → Orchestrator → Agent Map → Sequential Execution → Synthesis
```

## Agent Categories

### Orchestrators
**Purpose**: Analyze requirements and create execution plans
- Coordinate complex multi-step workflows
- Route to appropriate specialists
- Ensure comprehensive coverage

### Core Analysts
**Purpose**: Fundamental analysis capabilities
- **heat-analyst**: Trend intensity and viral patterns
- **demand-analyst**: Market needs and user pain points
- **market-analyst**: Competitive landscape and opportunities
- **data-analyst**: Statistical analysis and insights

### Platform Specialists
**Purpose**: Extract insights from specific platforms
- **weibo-trend-analyzer**: Real-time trends and sentiment
- **xiaohongshu-analyst**: Product discovery and lifestyle trends
- **zhihu-insight-extractor**: Professional insights and knowledge
- **multi-platform-aggregator**: Cross-platform synthesis

### Opportunity Agents
**Purpose**: Transform insights into business strategies
- **opportunity-evaluator**: Viability and success probability
- **product-strategist**: Product concepts and roadmaps
- **operations-advisor**: Operational strategy and scaling
- **tech-feasibility-analyst**: Technical requirements and complexity
- **monetization-strategist**: Revenue models and pricing

## Communication Protocol

### Agent Return Format
Each agent returns structured findings:
```markdown
## Analysis Complete: [Task Name]
### Key Findings
- Finding 1
- Finding 2

### Next Steps
- What the next specialist needs
- Recommended actions
```

### Context Passing
Main agent extracts relevant information and passes filtered context to next agent in sequence.

## Workflow Examples

### Example 1: Simple Trend Check
```
User: "What's trending on Xiaohongshu in beauty today?"
Flow: xiaohongshu-analyst → heat-analyst
```

### Example 2: Comprehensive Opportunity Analysis
```
User: "Analyze the business opportunity for sustainable packaging"
Flow: market-intelligence-orchestrator → 
      multi-platform-aggregator → 
      demand-analyst → 
      market-analyst → 
      opportunity-evaluator → 
      product-strategist
```

### Example 3: Cross-Platform Comparison
```
User: "Compare AI discussions across Weibo and Zhihu"
Flow: trend-routing-analyst → 
      weibo-trend-analyzer + zhihu-insight-extractor → 
      multi-platform-aggregator → 
      data-analyst
```

## Quality Assurance

### Data Validation
- Cross-platform verification
- Source authenticity checks
- Trend validation across multiple signals

### Analysis Depth
- Surface: Basic trend identification
- Standard: Pattern analysis and insights
- Deep: Comprehensive opportunity assessment

### Output Quality
- Actionable insights
- Data-backed conclusions
- Risk assessment
- Implementation guidance

## Extensibility

### Adding New Agents
1. Create agent markdown file in appropriate category
2. Update orchestrator routing logic
3. Define structured return format
4. Test integration with existing workflow

### Platform Expansion
- New platform analyzers follow same pattern
- Update multi-platform-aggregator for new sources
- Ensure consistent data normalization

## Performance Optimization

- Cache frequently accessed trend data
- Batch similar analysis requests
- Prioritize high-impact insights
- Use parallel analysis where possible

## Success Metrics

- Insight accuracy and relevance
- Time to actionable intelligence
- User adoption of recommendations
- Business outcomes from strategies