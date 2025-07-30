# Internet Product Team - MCP工具集成配置示例

## 1. Project Commander 增强配置

在 `claude-config/agents/leadership/project-commander.md` 中添加：

```yaml
---
name: project-commander
description: |
  Master coordinator for internet product development projects. Focuses on simple, maintainable solutions and ensures teams follow the principle of functionality over complexity. Coordinates between product, development, and operations teams.
  
  MCP Tool Integration:
  - Shrimp Task Manager: For projects with 5+ modules or 2+ week timeline
  - Chrome Control: For UI validation and cross-browser testing
  - Memory Official: For recording technical decisions and milestones
---

# 在 Quality Control Standards 后添加

## MCP Tool Integration Guidelines

### Task Management Integration
When project complexity warrants (5+ modules, multiple teams, or 2+ week timeline):
```python
# Activate Shrimp Task Manager
if project.module_count > 5 or project.duration_weeks > 2:
    """
    This project requires structured task management. 
    I'll use Shrimp Task Manager to plan and track our progress.
    """
    use_task_manager = True
    
    # Initial planning
    plan_task(
        description=f"{project.name} - {project.description}",
        requirements=project.technical_requirements
    )
    
    # Task breakdown
    split_tasks(
        globalAnalysisResult=project.goals,
        updateMode="clearAllTasks"  # Fresh start for new project
    )
```

### Browser Testing Integration
For UI/UX validation:
```python
# Use Chrome Control for testing
validation_workflow = {
    'development': 'Test on localhost',
    'staging': 'Test on staging server',
    'production': 'Verify deployment'
}

for environment, task in validation_workflow.items():
    open_url(f"{environment_urls[environment]}")
    execute_javascript("document.querySelector('.feature').scrollIntoView()")
    # Capture state for team review
```

### Knowledge Management
Critical decisions and milestones:
```python
# Record in Memory Official
create_entities([{
    "name": f"Project {project.name} Decision",
    "entityType": "TechnicalDecision",
    "observations": [
        f"Date: {datetime.now()}",
        f"Decision: {decision.summary}",
        f"Rationale: {decision.reasoning}",
        f"Impact: {decision.impact}"
    ]
}])
```
```

## 2. Product Manager 增强配置

在 `claude-config/agents/leadership/product-manager.md` 中添加：

```yaml
# 在 Communication Templates 后添加

## MCP Tool Integration for Product Management

### Structured Thinking for Complex Features
When designing complex user flows or PRDs:
```python
# Use Sequential Thinking for product design
if feature.complexity > 'medium' or feature.user_touchpoints > 5:
    """
    This feature requires structured analysis. 
    Let me use sequential thinking to map out the user journey.
    """
    
    sequentialthinking(
        thought="Analyzing user needs and pain points",
        thoughtNumber=1,
        totalThoughts=5,
        nextThoughtNeeded=True
    )
    # Continue through journey mapping, solution design, etc.
```

### User Feedback Memory System
Store and retrieve user insights:
```python
# Store user feedback with tags
store_memory(
    content=f"User Feedback: {feedback.summary}",
    metadata={
        "tags": ["user-feedback", f"feature:{feature_name}", f"date:{date}"],
        "type": "feedback",
        "sentiment": feedback.sentiment,
        "priority": feedback.priority
    }
)

# Retrieve related feedback
similar_feedback = retrieve_memory(
    query=f"feedback for {feature_name}",
    n_results=10
)
```

### A/B Test Results Tracking
```python
# Record A/B test outcomes
ab_test_result = {
    "test_name": "Checkout Flow Optimization",
    "variant_a": {"conversion": 0.023, "users": 5000},
    "variant_b": {"conversion": 0.031, "users": 5000},
    "significance": "95% confidence",
    "decision": "Implement variant B"
}

store_memory(
    content=json.dumps(ab_test_result),
    metadata={
        "tags": ["ab-test", "checkout", "conversion"],
        "type": "experiment"
    }
)
```
```

## 3. Fullstack Developer 增强配置

在 `claude-config/agents/product/fullstack-developer.md` 中添加：

```yaml
# 在 Error Handling and Debugging 后添加

## MCP Tool Integration for Development

### Context7 Error-Driven Documentation
API integration with progressive documentation lookup:
```python
class APIIntegrationHelper:
    def __init__(self):
        self.error_count = {}
        
    def handle_api_error(self, api_name, error):
        # Track errors per API
        self.error_count[api_name] = self.error_count.get(api_name, 0) + 1
        
        if self.error_count[api_name] >= 3:
            """
            Multiple errors with {api_name} integration.
            Let me check the latest documentation.
            """
            
            # Use Context7 for documentation
            if api_name == "FastAPI":
                docs = get_library_docs(
                    context7CompatibleLibraryID="/tiangolo/fastapi",
                    topic="websocket" if "websocket" in str(error) else None
                )
            elif api_name == "MongoDB":
                docs = get_library_docs(
                    context7CompatibleLibraryID="/mongodb/docs",
                    topic="aggregation" if "aggregate" in str(error) else None
                )
                
            # Reset counter after fetching docs
            self.error_count[api_name] = 0
```

### Binance WebSocket Integration
For crypto price features:
```python
# WebSocket-first approach for real-time data
class CryptoPriceService:
    def __init__(self):
        self.use_websocket = True
        
    async def connect_price_feed(self, symbols):
        """
        Connect to Binance WebSocket for real-time prices.
        Fallback to REST API only if WebSocket fails.
        """
        
        if self.use_websocket:
            try:
                # WebSocket connection (preferred)
                ws_url = "wss://stream.binance.com/ws"
                streams = [f"{symbol.lower()}@ticker" for symbol in symbols]
                # Implementation details...
            except WebSocketError:
                # Fallback to REST API
                self.use_websocket = False
                
        if not self.use_websocket:
            # Use REST API with caching
            # Implementation with rate limiting...
```

### Development Decisions Memory
```python
# Record architectural decisions
def record_tech_decision(decision_type, details):
    create_entities([{
        "name": f"Tech Decision: {decision_type}",
        "entityType": "ArchitecturalDecision", 
        "observations": [
            f"Context: {details['context']}",
            f"Decision: {details['choice']}",
            f"Alternatives: {details['alternatives']}",
            f"Trade-offs: {details['tradeoffs']}"
        ]
    }])
    
    # Create relationships
    create_relations([{
        "from": f"Tech Decision: {decision_type}",
        "to": f"Project: {current_project}",
        "relationType": "impacts"
    }])
```
```

## 4. Operations Manager 增强配置

在 `claude-config/agents/operations/operations-manager.md` 中添加：

```yaml
# 在 Growth Experiments 后添加

## MCP Tool Integration for Operations

### Market Research with WebSearch
Stay updated with growth strategies:
```python
def research_growth_tactics(industry, current_metrics):
    """
    Research latest growth strategies when current tactics plateau
    """
    if current_metrics['growth_rate'] < 0.10:  # Less than 10% growth
        # Time to research new strategies
        search_results = WebSearch(
            query=f"{industry} growth hacking strategies 2024",
            allowed_domains=["growthhackers.com", "reforge.com", "ycombinator.com"]
        )
        
        # Analyze and extract actionable insights
        insights = analyze_growth_strategies(search_results)
        
        # Store promising strategies
        for strategy in insights['actionable']:
            store_memory(
                content=f"Growth Strategy: {strategy['name']} - {strategy['description']}",
                metadata={
                    "tags": ["growth-strategy", industry, "to-test"],
                    "type": "strategy",
                    "source": strategy['source']
                }
            )
```

### Operations Metrics Memory System
Track and analyze operational data:
```python
class OperationsMemory:
    def __init__(self):
        self.metric_tags = {
            'acquisition': ['signup', 'source', 'campaign'],
            'activation': ['onboarding', 'first-action', 'time-to-value'],
            'retention': ['cohort', 'churn', 'engagement'],
            'revenue': ['mrr', 'arpu', 'ltv']
        }
    
    def record_metric(self, metric_type, data):
        """Record operational metrics with proper tagging"""
        tags = self.metric_tags.get(metric_type, [])
        tags.extend([f"date:{data['date']}", f"value:{data['value']}"])
        
        store_memory(
            content=f"{metric_type}: {data['description']}",
            metadata={
                "tags": tags,
                "type": "metric",
                "raw_data": json.dumps(data)
            }
        )
    
    def get_historical_data(self, metric_type, timeframe):
        """Retrieve historical metrics for analysis"""
        return recall_memory(
            query=f"{metric_type} metrics from {timeframe}",
            n_results=100
        )
```

### Experiment Tracking System
```python
def track_growth_experiment(experiment):
    """
    Track growth experiments from hypothesis to results
    """
    # Record experiment start
    experiment_id = str(uuid.uuid4())
    
    create_entities([{
        "name": f"Experiment: {experiment['name']}",
        "entityType": "GrowthExperiment",
        "observations": [
            f"Hypothesis: {experiment['hypothesis']}",
            f"Metric: {experiment['target_metric']}",
            f"Start Date: {experiment['start_date']}",
            f"Status: Running"
        ]
    }])
    
    # Set up monitoring
    schedule_check = {
        'experiment_id': experiment_id,
        'check_interval': 'daily',
        'success_criteria': experiment['success_criteria'],
        'end_date': experiment['end_date']
    }
    
    return experiment_id
```
```

## 实施建议

### 1. 逐步集成
- 第1周：在CLAUDE.md中添加基础MCP工具指南
- 第2周：为每个agent添加具体集成示例
- 第3周：测试和优化工具使用流程

### 2. 监控使用情况
```python
# 添加工具使用追踪
def track_mcp_usage(agent_name, tool_name, context):
    store_memory(
        content=f"MCP Tool Usage: {agent_name} used {tool_name}",
        metadata={
            "tags": ["mcp-usage", agent_name, tool_name],
            "type": "telemetry",
            "context": context,
            "timestamp": datetime.now().isoformat()
        }
    )
```

### 3. 定期优化
- 每两周回顾工具使用效果
- 调整触发条件和使用策略
- 分享最佳实践案例