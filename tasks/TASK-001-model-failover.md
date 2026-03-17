# TASK-001: 模型容灾与自动切换机制

**状态**: 🔴 待办

## 基本信息

| 项目 | 内容 |
|------|------|
| 任务ID | TASK-001 |
| 优先级 | 🔴 高 |
| 创建日期 | 2026-03-17 |
| 开始日期 | - |
| 完成日期 | - |
| 预计工时 | - |
| 实际工时 | - |
| 负责人 | - |

## 任务描述

实现 OpenClaw 的多模型容灾和自动兜底机制。当主模型（模型A）因 API token 耗尽、服务异常或网络故障无法响应时，系统自动切换到备用模型（模型B），确保服务的高可用性。

### 核心场景

1. **API Token 耗尽**: 模型A 的配额用完，返回 429 或类似错误
2. **服务异常**: 模型A 返回 5xx 错误或服务超时
3. **网络故障**: 连接超时、DNS 解析失败等网络层问题
4. **速率限制**: 触发限流策略时的降级处理

## 验收标准

- [ ] 支持配置主模型和多个备用模型（优先级队列）
- [ ] 自动检测模型故障（HTTP 状态码、超时、特定错误码）
- [ ] 故障时自动切换到下一个可用模型
- [ ] 支持配置切换策略（立即切换/重试后切换/手动切换）
- [ ] 记录模型切换事件到日志
- [ ] 主模型恢复后支持自动回切或手动回切
- [ ] 提供切换统计和健康检查接口

## 技术方案

### 方案一: 代理层拦截器（推荐）

在请求发送层增加拦截器，捕获异常后自动重试下一个模型：

```typescript
// 伪代码示例
class ModelFailoverHandler {
  private modelChain: ModelConfig[];
  private currentIndex: number = 0;

  async executeWithFailover(request: Request): Promise<Response> {
    for (let i = this.currentIndex; i < this.modelChain.length; i++) {
      try {
        const response = await this.callModel(this.modelChain[i], request);
        if (response.ok) return response;
      } catch (error) {
        this.logSwitchEvent(this.modelChain[i], error);
        continue; // 尝试下一个模型
      }
    }
    throw new Error('所有模型均不可用');
  }
}
```

### 方案二: 健康检查 + 路由表

定期健康检查维护可用模型列表，请求时从可用列表中选择：

```typescript
// 伪代码示例
interface ModelHealth {
  modelId: string;
  status: 'healthy' | 'degraded' | 'down';
  lastChecked: Date;
  failureCount: number;
}
```

## 需要做出的决策

这里有一个关于**切换策略**的决策需要你来做决定：

当主模型A故障时，以下哪种策略更符合你的需求？请直接在下方文件中编辑选择：

```typescript
// TODO: 请选择一种切换策略（删除其他选项）
type FailoverStrategy =
  | 'immediate'     // 立即切换：检测到错误立即使用模型B
  | 'retry-then-failover'  // 重试后切换：对模型A重试1-2次后再切换
  | 'manual'        // 手动切换：需要人工确认后才切换
  | 'circuit-breaker'; // 熔断模式：失败率达到阈值后才切换
```

**考虑因素**：
- `immediate`: 切换最快，但可能因偶发网络抖动而误切
- `retry-then-failover`: 更稳定，但会增加首次请求的延迟
- `manual`: 最安全，但需要人工值守
- `circuit-breaker`: 智能判断，但实现复杂度较高

## 相关文件/模块

- `src/config/model-config.ts` - 模型配置管理
- `src/core/model-client.ts` - 模型请求客户端
- `src/middleware/failover-handler.ts` - 容灾处理器（待创建）
- `src/types/model.ts` - 模型类型定义

## 依赖任务

- 无

## 备注

### 错误码映射参考

| 错误场景 | 常见状态码 | 处理建议 |
|---------|-----------|---------|
| Token 耗尽 | 429 | 立即切换 |
| 服务不可用 | 503, 502 | 立即切换 |
| 超时 | 408, 连接超时 | 重试一次后切换 |
| 限流 | 429 (rate limit) | 延迟后重试 |

### 配置示例（待确定）

```yaml
# openclaw.config.yml
models:
  primary:
    id: "gpt-4"
    provider: "openai"
    apiKey: "${OPENAI_API_KEY}"
  failover:
    - id: "claude-3-sonnet"
      provider: "anthropic"
      apiKey: "${ANTHROPIC_API_KEY}"
    - id: "deepseek-chat"
      provider: "deepseek"
      apiKey: "${DEEPSEEK_API_KEY}"

failover:
  strategy: "immediate"  # 等待你确认的策略
  retryCount: 1
  healthCheckInterval: 30000  # ms
  autoRecovery: true
```

---

## 进度记录

### 2026-03-17

- [x] 任务创建，需求整理
- [ ] 待确认：切换策略选择
