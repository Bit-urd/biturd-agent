# CLAUDE.md MCP工具集成补充内容

## 一、Internet Product Team 分支补充

在 `/claude-config/CLAUDE.md` 文件末尾添加：

```markdown
## MCP Tools Integration Guidelines

### When to Use MCP Tools

Our agents should use MCP tools judiciously, following these principles:

1. **Error-Driven Documentation** (Context7)
   - Try implementation with built-in knowledge first
   - After 2-3 errors, query latest documentation
   - Cache results for 15 minutes to avoid redundant queries

2. **Complex Project Management** (Shrimp Task Manager)
   - Projects with 5+ modules
   - Multi-week timelines
   - Cross-team coordination needs

3. **Real-Time Data** (Binance API)
   - Always prefer WebSocket over polling
   - Use REST API only as fallback
   - Implement proper rate limiting

4. **Knowledge Persistence** (Memory Services)
   - Technical decisions and rationale
   - User feedback and insights
   - Experiment results and learnings

### Agent-Specific Integration

**Project Commander**
- Use `plan_task` for complex projects (5+ modules)
- Chrome Control for cross-browser testing
- Memory Official for decision tracking

**Product Manager**
- Sequential Thinking for complex user journeys
- Memory Service for user feedback with tags: "user-feedback", "feature:X"
- WebSearch for market research when metrics plateau

**Fullstack Developer**
- Context7 after repeated API errors:
  ```
  Error count >= 3 → Query documentation
  FastAPI: /tiangolo/fastapi
  MongoDB: /mongodb/docs
  ```
- Binance WebSocket for real-time features

**Operations Manager**
- WebSearch for growth strategies when growth < 10%
- Memory Service for metrics: tag with "metric:type", "date:YYYY-MM"
- Sequential Thinking for retention analysis

### DO NOT
- Use tools for simple tasks
- Query documentation before encountering errors
- Store trivial information in memory
- Use polling when WebSocket is available
```

---

## 二、Market Analysis Agents 分支补充

在 `/market-analysis-agents/claude-config/CLAUDE.md` 文件末尾添加：

```markdown
## MCP Tools Integration for Market Analysis

### Research Mode Activation

Use `research_mode` when:
- Analyzing 3+ data sources
- Cross-platform trend comparison
- Deep industry insights needed

```python
research_mode(
    topic="具体研究主题",
    currentState="当前分析阶段",
    nextSteps="后续研究方向"
)
```

### Platform Data Collection

**Workflow for Multi-Platform Analysis:**
1. Chrome Control: Open target platforms
2. WebFetch: Extract page data
3. Memory Service: Cache with platform tags

```python
# Tag format for platform data
tags: ["platform:weibo", "trend:tech", "date:2024-01", "heat:high"]
```

### Opportunity Evaluation Tools

**Sequential Thinking**: Business viability analysis
- Market size assessment
- Competition analysis
- Risk evaluation

**Gemini Brainstorm**: Innovation exploration
```python
brainstorm(
    prompt="基于[趋势]的商业机会",
    domain="[行业领域]",
    constraints="[限制条件]"
)
```

### Memory Strategy for Trends

Store with structured tags:
- Platform source: "platform:xiaohongshu"
- Trend category: "category:beauty"
- Heat level: "heat:viral"
- Time: "date:2024-01-15"

### Performance Optimization

- Cache WebFetch results: 15 minutes
- Batch Chrome operations
- Reuse analysis templates
- Incremental data updates
```

---

## 三、Quant Trading Agent Team 分支补充

在 `/claude-config/CLAUDE.md` 文件末尾添加：

```markdown
## MCP Tools for Quantitative Trading

### Data Source Priority

1. **Binance WebSocket** (Primary)
   ```python
   streams = ["btcusdt@kline_4h", "btcusdt@depth20"]
   # Real-time data with minimal latency
   ```

2. **Binance REST API** (Fallback)
   - Historical data for backtesting
   - Rate limit: 1200 requests/minute
   - Cache frequently used data

### Strategy Development Workflow

**Sequential Thinking Integration:**
- Strategy logic design
- Risk model construction
- Signal optimization
- Use when strategy involves 3+ indicators

**Memory System for Parameters:**
```python
# Store optimization results
tags: ["strategy:ma_cross", "timeframe:4h", "sharpe:1.45"]
```

### Backtesting Best Practices

**Task Manager Usage:**
- Grid search with 50+ parameter combinations
- Multi-strategy comparison
- Walk-forward analysis tasks

**Knowledge Graph (Memory Official):**
- Entities: Strategies, Market Regimes, Parameters
- Relations: "performs_well_in", "optimized_for"
- Track strategy evolution

### Real-Time Monitoring

```python
# WebSocket health check
if not ws.connected:
    # Log disconnection
    # Attempt reconnect
    # Fallback to REST if needed
```

### DO NOT
- Use REST API for real-time data
- Store every tick in memory
- Run backtests without task planning
- Ignore WebSocket disconnections
```

---

## 四、Universal Dev Agent 分支补充

在 `/claude-config/CLAUDE.md` 文件末尾添加：

```markdown
## MCP Tools for Universal Development

### Documentation Requirements

**MANDATORY for Framework Agents:**

React Component Architect MUST:
1. Check React version compatibility
2. Query latest docs BEFORE implementation:
   ```
   Priority 1: context7 /facebook/react
   Priority 2: WebFetch react.dev
   ```

Django/Laravel/Rails Experts:
- Query docs after 2 framework-specific errors
- Cache documentation for session

### Tech Lead Orchestrator Integration

**Shrimp Task Manager Activation:**
- Architecture redesign (3+ components)
- Technical debt > 20% of codebase
- Major refactoring initiatives

**Decision Tracking:**
```python
# All architectural decisions must be recorded
create_entities([{
    "name": "Decision: API Gateway Selection",
    "entityType": "ArchitecturalDecision",
    "observations": ["Chose Kong over AWS API Gateway", "Reason: Self-hosted requirement"]
}])
```

### Universal Agent Guidelines

**API Architect:**
- WebSearch for standards comparison
- Sequential Thinking for API versioning strategy
- Memory: Tag with "api:rest", "version:2"

**Performance Optimizer:**
- Profile first, optimize second
- Document baseline metrics
- Track improvements in Memory

### Framework Detection Protocol

```python
if project_uses_react and react_version >= 18:
    mandatory_doc_check = True
    topics = ["hooks", "suspense", "concurrent"]
```

### Caching Strategy

- Context7 docs: Cache entire session
- WebSearch results: 30 minutes
- Framework detection: Until file change

### Quality Enforcement

Before marking any task complete:
1. Run framework-specific linters
2. Check type safety
3. Verify against latest docs
4. Record decisions in Memory
```

---

## 实施步骤

1. **立即实施**：将对应内容添加到各分支的CLAUDE.md文件末尾
2. **测试验证**：在实际任务中测试MCP工具集成
3. **持续优化**：根据使用反馈调整触发条件

## 注意事项

- 这些是**补充内容**，不要删除原有CLAUDE.md内容
- 根据实际使用情况调整工具触发条件
- 定期更新Context7库的映射关系
- 保持文档简洁，避免过度规范化