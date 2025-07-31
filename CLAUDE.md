# Claude Agent 使用指南

## n8n工作流设计Agent

### 概述
n8n工作流设计Agent是一个专业的自动化工作流设计工具，能够根据自然语言描述自动生成完整的n8n工作流配置。

### 使用方法

#### 1. 基础使用
```javascript
import { createN8nWorkflowAgent } from './agents/n8n-workflow-agent.js';
import nodeDefinitions from './node.json';

const agent = createN8nWorkflowAgent(nodeDefinitions);
const result = await agent.executeWorkflowDesign('你的需求描述');
```

#### 2. 需求描述示例

**简单需求:**
- "每天早上9点发送邮件报告"
- "监听webhook并保存数据到数据库"
- "从API获取数据并转换格式"

**复杂需求:**
```
创建一个自动化工作流：
1. 每小时从MySQL查询新订单
2. 使用GPT分析订单趋势
3. 生成报表保存到Google Sheets
4. 如果有异常，发送Slack通知
```

### 主要功能

1. **智能需求分析**
   - 自动识别触发器类型（定时、webhook、手动等）
   - 提取所需的集成服务（数据库、API、通知工具等）
   - 分析数据流和处理逻辑

2. **自动节点生成**
   - 根据需求创建合适的节点
   - 自动配置节点参数
   - 智能连接节点关系

3. **工作流优化**
   - 优化节点布局
   - 验证连接完整性
   - 添加错误处理

### 支持的集成

- **数据库**: MySQL, PostgreSQL, MongoDB, Redis
- **云服务**: Google Sheets, Gmail, AWS, Azure
- **通讯工具**: Slack, Discord, Telegram, Email
- **AI服务**: OpenAI, Anthropic
- **开发工具**: GitHub, GitLab, Jira
- **其他**: HTTP请求, Webhook, 代码执行

### 输出格式

生成的工作流为标准n8n JSON格式，包含：
- 工作流配置文件（.json）
- 实现指南文档
- 节点配置说明
- 测试建议

### 最佳实践

1. **清晰描述需求**
   - 明确触发条件和时间
   - 详细说明数据来源和目标
   - 指出需要的处理逻辑

2. **分步实现**
   - 先实现核心功能
   - 逐步添加附加功能
   - 最后优化性能

3. **测试验证**
   - 使用测试数据验证
   - 检查错误处理
   - 验证整体流程

### 常见问题

**Q: 生成的工作流如何使用？**
A: 将生成的JSON文件导入n8n即可使用，可能需要配置相关服务的API密钥。

**Q: 支持哪些触发方式？**
A: 支持定时触发、Webhook、手动触发、事件触发等多种方式。

**Q: 如何处理复杂逻辑？**
A: 可以使用代码节点（JavaScript）实现复杂的数据处理逻辑。

### 扩展开发

可以通过继承`N8nWorkflowAgent`类来扩展功能：

```javascript
class CustomN8nAgent extends N8nWorkflowAgent {
  // 自定义分析逻辑
  analyzeUserRequirement(requirement) {
    // 实现自定义分析
  }
}
```

### 注意事项

1. 生成的工作流可能需要根据实际情况微调
2. 某些集成服务需要配置认证信息
3. 复杂场景可能需要手动优化节点参数

## 其他Agent使用说明

（待添加其他Agent的使用说明）