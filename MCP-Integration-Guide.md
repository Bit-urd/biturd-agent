# MCP工具集成方案 - Biturd Agent Teams

## 概述
本方案为四个agent团队分支提供MCP工具的合理集成策略，遵循"适时适用"原则，避免过度使用。

## 核心集成原则

### 1. 渐进式使用策略
- **优先使用内置知识库**：先尝试使用agent自带的知识和经验
- **错误驱动查询**：在遇到2-3次错误后再使用Context7获取最新文档
- **任务驱动选择**：根据具体任务需求选择合适的MCP工具
- **避免硬性使用**：不要为了使用工具而使用工具

### 2. 工具使用时机
```yaml
优先级顺序:
  1. Agent内置知识和模板
  2. 项目现有代码和文档
  3. 基础Web搜索和验证
  4. MCP工具辅助（必要时）
```

---

## 一、Internet Product Team 分支

### 1.1 适用场景与集成点

#### Project Commander (项目指挥官)
```yaml
MCP工具集成:
  Shrimp Task Manager:
    使用时机:
      - 项目规模超过5个以上功能模块
      - 需要多团队协同开发
      - 项目周期超过2周
    集成方式: |
      # 在项目初始化时
      "对于这个复杂的电商项目，我将使用Shrimp Task Manager来规划和分解任务"
      
  Chrome Control:
    使用时机:
      - 需要验证UI实现效果
      - 进行端到端测试
      - 检查跨浏览器兼容性
      
  Memory Official:
    使用时机:
      - 记录重要技术决策
      - 保存项目里程碑
      - 存储团队知识
```

#### Product Manager (产品经理)
```yaml
MCP工具集成:
  Sequential Thinking:
    使用时机:
      - 复杂功能的PRD编写
      - 用户旅程设计
      - 产品路线图规划
    示例: |
      "让我使用结构化思维来分析这个支付流程的用户体验"
      
  Memory Service:
    使用时机:
      - 记录用户反馈和痛点
      - 保存竞品分析结果
      - 存储A/B测试数据
```

#### Fullstack Developer (全栈开发工程师)
```yaml
MCP工具集成:
  Context7:
    使用时机:
      - FastAPI新特性使用失败2次后
      - MongoDB聚合管道语法错误
      - 第三方API集成文档查询
    错误驱动示例: |
      # 第一次尝试
      @app.websocket("/ws")
      async def websocket_endpoint(websocket: WebSocket):
          # 错误：方法不存在
          
      # 第二次尝试  
      @app.ws("/ws")
      async def websocket_endpoint(ws: WebSocket):
          # 错误：装饰器错误
          
      # 使用Context7
      "我需要查询FastAPI最新的WebSocket文档"
      
  Binance API (通过WebSocket优先):
    使用时机:
      - 实现加密货币价格展示
      - 构建交易监控功能
    注意: "优先使用WebSocket而非轮询"
```

#### Operations Manager (运营经理)
```yaml
MCP工具集成:
  WebSearch:
    使用时机:
      - 研究最新增长策略
      - 查找行业案例研究
      - 获取市场数据
      
  Memory Service:
    使用时机:
      - 记录运营实验结果
      - 保存用户行为模式
      - 存储转化率数据
```

### 1.2 具体集成示例

```python
# fullstack-developer 在 CLAUDE.md 中的配置补充
## API调试协议补充

当遇到第三方API错误时：
1. 首次尝试：基于错误信息调整
2. 二次尝试：检查请求格式和认证
3. 三次失败后：使用Context7查询最新API文档
   ```
   "FastAPI WebSocket实现出现错误，让我查询最新文档"
   context7: /tiangolo/fastapi
   查询: "websocket implementation"
   ```

## 任务管理集成

对于复杂项目（>5个模块），project-commander应该：
1. 使用 plan_task 进行初始规划
2. 使用 split_tasks 分解为可执行子任务
3. 分配给团队成员时包含验证标准
```

---

## 二、Market Analysis Agents 分支

### 2.1 适用场景与集成点

#### Market Intelligence Orchestrator
```yaml
MCP工具集成:
  Shrimp Task Manager (research_mode):
    使用时机:
      - 多平台数据聚合分析
      - 深度行业研究
      - 竞品全面分析
    集成示例: |
      "进入研究模式，系统性分析AI教育市场机会"
      research_mode(
        topic="AI教育市场分析",
        currentState="收集各平台趋势数据",
        nextSteps="分析用户需求和竞争格局"
      )
      
  Chrome Control:
    使用时机:
      - 自动化数据收集
      - 多标签页信息聚合
      - 实时监控热点
```

#### Platform Analyzers (平台分析师)
```yaml
MCP工具集成:
  WebFetch + Chrome:
    使用时机:
      - 获取实时热搜数据
      - 抓取平台趋势信息
      - 监控KOL动态
    工作流程: |
      1. Chrome打开目标平台
      2. WebFetch获取页面数据
      3. 结构化分析提取
      
  Memory Service:
    使用时机:
      - 存储历史热点模式
      - 记录爆款特征
      - 保存KOL影响力数据
    标签系统: |
      tags: "platform:weibo,type:trend,date:2024-01"
```

#### Opportunity Evaluator
```yaml
MCP工具集成:
  Sequential Thinking:
    使用时机:
      - 商业可行性分析
      - 风险评估
      - 投资回报计算
      
  Gemini CLI (brainstorm模式):
    使用时机:
      - 创新商业模式探索
      - 产品差异化策略
      - 市场切入点寻找
    示例: |
      brainstorm(
        prompt="基于小红书美妆趋势的商业机会",
        domain="beauty-tech",
        constraints="初创团队，50万启动资金"
      )
```

### 2.2 具体集成示例

```yaml
# market-intelligence-orchestrator 增强配置
## MCP工具使用指南

### 研究模式激活条件
- 分析涉及3个以上数据源
- 需要跨平台趋势对比
- 进行深度行业洞察

### 工具协同模式
1. 数据收集阶段
   - Chrome Control: 打开多个平台页面
   - WebFetch: 批量获取数据
   - Memory Service: 缓存原始数据

2. 分析处理阶段
   - Sequential Thinking: 结构化分析
   - Memory Service: 存储分析结果
   - 标签: "analysis:trend,industry:education,date:2024-01"

3. 洞察生成阶段
   - Gemini brainstorm: 商业创意生成
   - Sequential Thinking: 可行性验证
```

---

## 三、Quant Trading Agent Team 分支

### 3.1 适用场景与集成点

#### Trading Commander
```yaml
MCP工具集成:
  Binance API:
    使用时机:
      - 获取实时市场数据
      - 历史数据回测
      - 订单簿深度分析
    优先级: |
      1. WebSocket实时数据流
      2. REST API历史数据
      3. 避免高频轮询
      
  Sequential Thinking:
    使用时机:
      - 策略逻辑设计
      - 风险模型构建
      - 交易信号优化
```

#### Indicator Analyst
```yaml
MCP工具集成:
  Context7:
    使用时机:
      - 新指标公式验证
      - TA-Lib函数查询
      - 指标组合优化
    错误驱动: |
      # 尝试实现自定义指标失败后
      "查询TA-Lib中Williams %R的正确实现"
      
  Memory Service:
    使用时机:
      - 保存优化参数组合
      - 记录指标表现
      - 存储市场状态关联
```

#### Backtest Engineer
```yaml
MCP工具集成:
  Shrimp Task Manager:
    使用时机:
      - 大规模回测任务管理
      - 参数优化网格搜索
      - 多策略对比测试
      
  Memory Official:
    使用时机:
      - 记录回测结果
      - 保存最优参数
      - 构建策略知识库
    知识图谱: |
      实体: 策略、市场状态、参数组合
      关系: 表现关联、适用条件
```

### 3.2 具体集成示例

```python
# trading-commander 配置增强
## 实时数据获取协议

### Binance WebSocket集成
```python
# 优先使用WebSocket
ws_streams = [
    "btcusdt@kline_4h",  # K线数据流
    "btcusdt@depth20",    # 订单簿深度
    "btcusdt@trade"       # 实时成交
]

# 仅在WebSocket不可用时使用REST
if not ws_connected:
    # 使用REST API作为备选
    use_binance_rest_api()
```

### 策略开发工作流
1. 使用Sequential Thinking设计策略逻辑
2. 通过Binance API获取历史数据
3. Backtest Engineer执行回测
4. Memory Service保存优化结果
```

---

## 四、Universal Dev Agent 分支

### 4.1 适用场景与集成点

#### Tech Lead Orchestrator
```yaml
MCP工具集成:
  Shrimp Task Manager:
    使用时机:
      - 大型项目架构设计
      - 技术债务清理计划
      - 重构任务分解
      
  Context7:
    使用时机:
      - 框架选型决策
      - 最佳实践查询
      - 性能优化方案
```

#### Specialized Framework Agents
```yaml
React Component Architect:
  Context7:
    使用时机:
      - React 18新特性使用
      - Hooks模式最佳实践
      - 性能优化技巧
    强制要求: |
      "实现任何React功能前，必须先获取最新文档"
      优先级: 
      1. context7: /facebook/react
      2. WebFetch: react.dev
      
Django Backend Expert:
  Context7:
    使用时机:
      - Django 4.x新特性
      - 异步视图实现
      - ORM优化查询
      
Laravel Backend Expert:
  Context7:
    使用时机:
      - Laravel 10特性
      - Eloquent高级用法
      - 队列系统配置
```

#### Universal Agents
```yaml
API Architect:
  WebSearch:
    使用时机:
      - REST vs GraphQL决策
      - API网关选型
      - 认证方案比较
      
  Sequential Thinking:
    使用时机:
      - API版本策略制定
      - 资源模型设计
      - 错误处理规范
```

### 4.2 具体集成示例

```yaml
# tech-lead-orchestrator 增强配置
## 框架特定文档获取策略

### React项目检测
if project.uses_react:
  mandatory_steps:
    1. "获取React最新文档"
       context7: /facebook/react
       topics: ["hooks", "suspense", "server-components"]
    2. "检查项目React版本兼容性"
    3. "应用当前最佳实践"

### 通用框架支持
for framework in detected_frameworks:
  if framework not in cached_docs:
    steps:
      1. 尝试context7获取官方文档
      2. 失败则使用WebSearch
      3. 缓存15分钟避免重复查询
```

---

## 工具使用最佳实践

### 1. 避免过度使用
```yaml
错误示例:
  ❌ 每个任务都使用Sequential Thinking
  ❌ 简单CRUD也查询Context7
  ❌ 所有数据都存入Memory

正确示例:
  ✅ 复杂决策时使用Sequential Thinking
  ✅ 遇到具体错误后查询Context7
  ✅ 只存储关键决策和知识
```

### 2. 工具组合使用
```yaml
场景驱动组合:
  市场研究:
    - Chrome Control + WebFetch (数据收集)
    - Sequential Thinking (分析框架)
    - Memory Service (结果存储)
    
  技术实现:
    - Context7 (文档查询)
    - Shrimp Task Manager (任务分解)
    - Memory Official (知识积累)
    
  策略回测:
    - Binance API (数据获取)
    - Sequential Thinking (策略设计)
    - Memory Service (参数保存)
```

### 3. 性能优化建议
```yaml
缓存策略:
  - WebFetch结果缓存15分钟
  - Context7文档本地缓存
  - Binance数据增量更新
  
批处理:
  - Chrome多标签页并行操作
  - Memory批量写入
  - Task Manager批量创建
  
限流保护:
  - API调用频率限制
  - 错误重试机制
  - 降级方案准备
```

---

## 实施建议

### 第一阶段：基础集成（第1-2周）
1. 在各分支CLAUDE.md中添加MCP工具使用指南
2. 为关键agent添加工具集成示例
3. 建立错误驱动的Context7查询机制

### 第二阶段：深度应用（第3-4周）
1. 实现复杂场景的工具组合使用
2. 建立Memory知识库体系
3. 优化工具调用性能

### 第三阶段：持续优化（第5周起）
1. 收集使用反馈
2. 调整集成策略
3. 扩展新的应用场景

---

## 总结

MCP工具的集成应该是**辅助而非主导**，始终以解决实际问题为目标。通过合理的集成策略，可以显著提升agent团队的能力，但要避免为了使用工具而使用工具的情况。记住：**最好的工具是在正确的时机使用的工具**。