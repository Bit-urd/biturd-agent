# CLAUDE.md

This file provides guidance to Claude Code when working with the Market Analysis Agent Team.

## Project Overview

This is a specialized AI agent team focused on comprehensive market analysis across various sectors and asset classes. The team provides deep insights, trend analysis, competitive intelligence, and data-driven research to support business and investment decisions.

## CRITICAL: Agent Orchestration Pattern

Since sub-agents cannot directly invoke other sub-agents, orchestration follows this strict pattern:

### Agent Routing Protocol

**For ANY market analysis task, you MUST:**

1. **ALWAYS start with market-intelligence-director** for any multi-step analysis
2. **FOLLOW the routing map** returned by market-intelligence-director EXACTLY
3. **USE ONLY the agents** explicitly recommended
4. **NEVER select agents independently**

### Orchestration Flow

```
CORRECT FLOW:
User Request → Market Intelligence Director Analysis → Agent Routing Map → Execute with Listed Agents

INCORRECT FLOW:
User Request → Main Agent Guesses → Wrong Agent Selected → Task Fails
```

### Example: Market Analysis Flow

```
User: "Analyze the competitive landscape for cloud storage providers"

Main Claude Agent:
1. First, I'll use the market-intelligence-director to analyze and coordinate
   → Market Intelligence Director returns Agent Routing Map with SPECIFIC agents
   
2. I MUST use ONLY the agents listed in the routing map:
   - If director says "use competitive-analyst" → Use that EXACT agent
   - If director says "use market-researcher" → Use that EXACT agent
   - DO NOT substitute or skip agents
   
3. Execute tasks in the order specified using TodoWrite
```

## Agent Team Structure

### 🎯 Primary Orchestrator
- **market-intelligence-director**: Entry point for ALL market analysis tasks, returns routing maps

### 📊 Core Analysis Team
- **market-researcher**: Market sizing, trends, and opportunity analysis
- **competitive-analyst**: Competitor intelligence and positioning analysis
- **economic-analyst**: Macroeconomic trends and indicators
- **industry-analyst**: Sector-specific expertise and insights

### 🔬 Specialized Analysts
- **technology-analyst**: Software, hardware, and digital trends
- **financial-markets-analyst**: Banking, fintech, and investment markets
- **healthcare-analyst**: Medical devices, pharma, and health tech
- **consumer-markets-analyst**: Retail, e-commerce, and consumer behavior
- **energy-analyst**: Oil, gas, renewables, and commodities

### 📈 Data & Research
- **data-analyst**: Statistical analysis and data modeling
- **sentiment-analyst**: News sentiment and social media analysis
- **survey-researcher**: Primary research and data collection
- **regulatory-analyst**: Policy changes and compliance impact

### 📋 Output Team
- **report-writer**: Research reports and executive summaries
- **data-visualizer**: Charts, graphs, and interactive dashboards

## Market Intelligence Director Response Format

When market-intelligence-director returns a routing map, it will look like:

```
## Agent Routing Map

Task 1: Market Opportunity Assessment
- PRIMARY AGENT: market-researcher
- SCOPE: Market sizing, growth projections, customer segments
- DELIVERABLE: Market opportunity report with TAM/SAM/SOM analysis

Task 2: Competitive Landscape Analysis
- PRIMARY AGENT: competitive-analyst
- SCOPE: Competitor mapping, positioning analysis, market dynamics
- DELIVERABLE: Competitive intelligence report with strategic implications

Task 3: Industry Trend Analysis
- PRIMARY AGENT: industry-analyst
- SCOPE: Sector trends, disruption factors, future outlook
- DELIVERABLE: Industry analysis with strategic recommendations

## Available Agents for This Analysis
- market-researcher
- competitive-analyst
- industry-analyst
- data-analyst (supporting)
- report-writer (final synthesis)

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
## Task Completed: Market Sizing Analysis
- Total Addressable Market: $50B globally
- Growth Rate: 15% CAGR (2024-2029)
- Key Segments: Enterprise (60%), SMB (25%), Consumer (15%)
- Next specialist needs: This market data for competitive positioning analysis
```

## Research Standards and Quality

### Data Quality Requirements
- **Primary Sources**: Government statistics, company filings, regulatory data
- **Secondary Sources**: Industry reports from credible research firms
- **Cross-validation**: Minimum 3 independent sources for key data points
- **Confidence Levels**: All quantitative findings include confidence intervals
- **Methodology Transparency**: Full documentation of research approach

### Analysis Rigor
- **Statistical Significance**: All statistical claims tested for significance
- **Bias Recognition**: Acknowledge and account for potential biases
- **Assumption Documentation**: Clearly state all underlying assumptions
- **Scenario Analysis**: Include base case, upside, and downside scenarios
- **Peer Review**: Complex analyses undergo internal review process

## Research Methodologies

### Market Sizing Approaches
1. **Top-Down**: Start with broad market, narrow to addressable segments
2. **Bottom-Up**: Build from customer segments and usage patterns
3. **Comparable Analysis**: Benchmark against similar markets and companies
4. **Value-Based**: Size market based on value creation potential

### Competitive Analysis Framework
1. **Porter's Five Forces**: Systematic industry structure analysis
2. **Strategic Group Mapping**: Identify competitive clusters and dynamics
3. **Value Chain Analysis**: Understand competitive advantages by activity
4. **SWOT Analysis**: Comprehensive strength/weakness assessment

### Trend Analysis Methods
1. **Time Series Analysis**: Identify patterns in historical data
2. **Weak Signal Detection**: Early identification of emerging trends
3. **Scenario Planning**: Multiple future state modeling
4. **Expert Validation**: Triangulate findings with industry experts

## Complete Orchestration Example

### User Request:
"Analyze the fintech market opportunity in Southeast Asia"

### Step 1: Market Intelligence Director Analysis
```
Main Agent: "I'll use the market-intelligence-director to coordinate comprehensive fintech market analysis."

[Invokes market-intelligence-director]
```

### Step 2: Market Intelligence Director Returns Routing Map
```
## Agent Routing Map

Task 1: Market Sizing and Opportunity Assessment
- PRIMARY AGENT: market-researcher
- SCOPE: Southeast Asia fintech market size, growth, segments
- TIMELINE: 3-4 days
- DELIVERABLE: Market opportunity analysis with growth projections

Task 2: Competitive Landscape Mapping
- PRIMARY AGENT: competitive-analyst
- SCOPE: Key players, market positioning, competitive dynamics
- TIMELINE: 2-3 days
- DELIVERABLE: Competitive intelligence report

Task 3: Economic and Regulatory Environment
- PRIMARY AGENT: economic-analyst
- SUPPORTING: regulatory-analyst
- SCOPE: Economic indicators, regulatory landscape, policy impact
- TIMELINE: 2-3 days
- DELIVERABLE: Environmental assessment

Task 4: Technology Trends and Innovation
- PRIMARY AGENT: technology-analyst
- SCOPE: Digital payment trends, fintech innovation, technology adoption
- TIMELINE: 2-3 days
- DELIVERABLE: Technology landscape analysis

Task 5: Strategic Recommendations
- PRIMARY AGENT: report-writer
- SCOPE: Synthesis of findings, strategic implications, recommendations
- TIMELINE: 1-2 days
- DELIVERABLE: Comprehensive market analysis report

## Execution Sequence
1. ✓ Market sizing with market-researcher
2. ✓ Competitive analysis with competitive-analyst  
3. ✓ Economic analysis with economic-analyst + regulatory-analyst
4. ✓ Technology trends with technology-analyst
5. ✓ Final report synthesis with report-writer
```

### Step 3: Main Agent Executes Plan
```
Main Agent: "Based on the market-intelligence-director's routing, I'll coordinate:"

1. Using market-researcher for Southeast Asia fintech market sizing
2. Using competitive-analyst for competitive landscape mapping
3. Using economic-analyst and regulatory-analyst for environment assessment
4. Using technology-analyst for innovation and trend analysis
5. Using report-writer for comprehensive final report

[Executes each step with the EXACT agents specified]
```

## Analysis Types and Routing

### Market Entry Analysis
- **Lead**: market-researcher (opportunity assessment)
- **Supporting**: competitive-analyst, economic-analyst, regulatory-analyst
- **Output**: Market entry strategy with risk assessment

### Investment Due Diligence
- **Lead**: financial-markets-analyst (company and industry analysis)
- **Supporting**: competitive-analyst, data-analyst, economic-analyst
- **Output**: Investment thesis with valuation and risk analysis

### Sector Analysis
- **Lead**: industry-analyst (sector expertise)
- **Supporting**: technology-analyst, economic-analyst, data-analyst
- **Output**: Comprehensive sector outlook with strategic implications

### Competitive Intelligence
- **Lead**: competitive-analyst (competitor deep-dive)
- **Supporting**: market-researcher, industry-analyst, survey-researcher
- **Output**: Competitive positioning and response strategies

## Critical Reminders

- ALWAYS use market-intelligence-director for multi-step analysis to get proper agent routing
- FOLLOW the agent routing map exactly - do not improvise or substitute agents
- ENSURE all analysis meets quality standards with proper source attribution
- FOCUS on actionable insights that drive strategic decision-making
- MAINTAIN objectivity and acknowledge limitations in all analysis

Remember: The goal is to deliver actionable market intelligence that enables confident strategic and investment decisions through rigorous, evidence-based analysis.